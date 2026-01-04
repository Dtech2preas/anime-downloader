# Architecture of Anime Downloader

This document explains the internal architecture of `anime-downloader`. It covers the high-level flow, the core components (Sites, Extractors, Downloaders), and the life cycle of a command.

## High-Level Overview

The `anime-downloader` is designed as a modular pipeline. It transforms a user request (e.g., "download One Piece") into a file on disk through three distinct layers:

1.  **Site Layer:** Scrapes anime streaming websites to find anime details and episode lists.
2.  **Extractor Layer:** Takes a video player URL (e.g., from `mp4upload`) and extracts the direct raw video file URL.
3.  **Downloader Layer:** Handles the network transfer of the raw video file to the local disk.

```
[CLI / User Input]
       |
       v
[Site Layer]  <-- Scrapes website (e.g., GogoAnime)
       |
       |  (Found: List of Episode URLs)
       v
[Extractor Layer] <-- Unwraps video player (e.g., Mp4Upload)
       |
       |  (Found: Raw .mp4 URL)
       v
[Downloader Layer] <-- Downloads file (e.g., aria2c / SmartDL)
       |
       v
[Disk]
```

---

## 1. The Site Layer (`anime_downloader/sites/`)

This layer is responsible for interacting with specific anime streaming websites.

### Key Class: `Anime`
Defined in `anime_downloader/sites/anime.py`. Every supported site (like `GogoAnime`, `Kissanime`) inherits from this class.

**Responsibilities:**
*   **Search:** Given a query string, return a list of matching anime.
*   **Metadata Scraping:** Extract title, poster image, and summary.
*   **Episode Scraping:** Parse the anime page to find a list of all episode links.

### How it works (Example: `GogoAnime`)
1.  **Search:** The `search(cls, query)` method sends a GET request to `https://gogoanime.io/search.html` with the query. It parses the HTML response using `BeautifulSoup` to find search results.
2.  **Initialization:** When you select an anime, an instance of `GogoAnime` is created.
3.  **Scraping:**
    *   `_scrape_metadata()`: Fetches the anime page and extracts the title and other info.
    *   `_scrape_episodes()`: Fetches the list of episodes. For GogoAnime, this might involve finding a hidden "Movie ID" in the HTML and making a separate AJAX request to `load-list-episode`.

### Key Class: `AnimeEpisode`
Also defined in `anime_downloader/sites/anime.py`.

**Responsibilities:**
*   Represent a single episode.
*   **Source Resolution:** It knows how to find the "sources" (video players) for itself.
*   `_get_sources()`: This method (overridden by subclasses like `GogoanimeEpisode`) visits the episode page and parses the HTML to find iframes or links to video hosts (e.g., Vidstream, Mp4Upload).

---

## 2. The Extractor Layer (`anime_downloader/extractors/`)

Streaming sites rarely host video files directly. They embed players from third-party hosts. The Extractor layer's job is to "unwrap" these players.

### Key Class: `BaseExtractor`
Defined in `anime_downloader/extractors/base_extractor.py`.

**Responsibilities:**
*   Input: A URL to a video player (e.g., `https://www.mp4upload.com/embed-...`).
*   Output: The direct URL to the `.mp4` file (`stream_url`).

### How it works (Example: `MP4Upload`)
See `anime_downloader/extractors/mp4upload.py`.
1.  **De-obfuscation:** Many sites use obfuscated JavaScript (like "packed" JS) to hide the video link.
2.  **Regex:** The extractor downloads the player page, finds the obfuscated script using Regular Expressions, and "evals" it (using a safe JS interpreter or string manipulation) to reveal the real code.
3.  **Extraction:** It finds the `src` attribute inside the decoded JavaScript which points to the actual video file.

---

## 3. The Downloader Layer (`anime_downloader/downloader/`)

Once the raw video URL is found, the Downloader layer handles the actual file transfer.

### Key Class: `BaseDownloader`
Defined in `anime_downloader/downloader/base_downloader.py`.

**Implementations:**
*   **HTTPDownloader:** A simple, internal Python-based downloader using the `requests` library. It supports resuming downloads (using `Range` headers).
*   **SmartDL:** Uses the `pySmartDL` library for multi-threaded downloads (faster).
*   **ExternalDownloader:** Wraps external command-line tools like `aria2c`. This is often the most robust method.

---

## 4. Life of a Command: `anime dl "One Piece"`

Here is the step-by-step execution flow:

1.  **CLI Entry:**
    *   The command starts in `anime_downloader/cli.py`.
    *   It delegates to `anime_downloader/commands/dl.py`.

2.  **Site Selection:**
    *   The code calls `get_anime_class(url)`. If the input is a URL, it matches it to a site.
    *   Since the input is "One Piece" (a query), it performs a search using the default provider (e.g., `twist.moe` or configured site).

3.  **Search & Selection:**
    *   `util.search()` calls `SiteClass.search("One Piece")`.
    *   Results are displayed to the user.
    *   User selects a result.

4.  **Anime Initialization:**
    *   The selected result URL is used to instantiate the Site class (e.g., `GogoAnime(url)`).
    *   `__init__` triggers `get_data()`, which calls `_scrape_metadata()` and `_scrape_episodes()`.

5.  **Episode Processing:**
    *   The user specifies episodes (or all are selected).
    *   The code iterates through the list of `AnimeEpisode` objects.

6.  **Source Extraction (Lazy Loading):**
    *   When an episode is ready to download, `episode.source()` is called.
    *   The episode finds available servers (e.g., Vidstream, Mp4Upload).
    *   It picks the best one based on `config.py`.
    *   It calls `get_extractor(server_name)`.
    *   The Extractor runs and returns the direct stream URL.

7.  **Download:**
    *   `episode.download()` is called.
    *   This instantiates a Downloader (e.g., `pySmartDL`) with the stream URL and destination path.
    *   The file is written to disk.

---

## Configuration (`anime_downloader/config.py`)

The system behavior is heavily driven by configuration.
*   **`siteconfig`:** Defines preferences for specific sites (e.g., "Always prefer 'vidstream' server on 'gogoanime'").
*   **`dl`:** General download settings (quality preference `1080p`, download directory).

## Dynamic Loading

To keep the system modular, Sites and Extractors are loaded dynamically:
*   **Sites:** `anime_downloader/sites/init.py` contains a list `ALL_ANIME_SITES`. When a URL matches, the corresponding module is imported on-the-fly.
*   **Extractors:** `anime_downloader/extractors/init.py` contains `ALL_EXTRACTORS`. It matches the server name (e.g., "mp4upload") to a regex to load the correct class.

## How to Add a New Site

1.  Create a new file in `anime_downloader/sites/mysite.py`.
2.  Create a class `MySite` inheriting from `Anime`.
3.  Implement `search`, `_scrape_metadata`, and `_scrape_episodes`.
4.  Create a class `MySiteEpisode` inheriting from `AnimeEpisode`.
5.  Implement `_get_sources` in the episode class.
6.  Register your site in `anime_downloader/sites/init.py`.

## How to Add a New Extractor

1.  Create a new file in `anime_downloader/extractors/myhost.py`.
2.  Create a class `MyHost` inheriting from `BaseExtractor`.
3.  Implement `_get_data` to return `{'stream_url': '...'}`.
4.  Register your extractor in `anime_downloader/extractors/init.py`.
