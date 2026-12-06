# TuteDude Courses Data API

Structured JSON catalog and curriculum endpoints for TuteDude courses, served via `https://skills.shortify.cc.cd`.

## Base URL

```text
[https://skills.shortify.cc.cd](https://skills.shortify.cc.cd)


All endpoints below are publicly accessible over `HTTPS` and return UTF-8 encoded `JSON`.

## API Reference

### 1. All Courses Catalog

Retrieve a summary list of all available courses, including course IDs, pricing metadata, active status, and asset references.

* **Endpoint:** `GET https://skills.shortify.cc.cd/courses.json`
* **Method:** `GET`
* **Example Request:**
```bash
curl -X GET "[https://skills.shortify.cc.cd/courses.json](https://skills.shortify.cc.cd/courses.json)"

```



### 2. Specific Course Curriculum & Metadata

Retrieve the full course payload, including syllabus modules, lecture URLs, mentor assignments, and lecture durations.

* **Endpoint:** `GET https://skills.shortify.cc.cd/{folderName}/{course_slug}.json`
* **Method:** `GET`
* **Path Parameters:**
* `folderName` — URL-encoded category folder name (e.g., `AI%20%26%20ML`, `Data%20Science%20%26%20Analytics`, `Software%20Development`).
* `course_slug` — Lowercase course identifier (e.g., `dsawithjava`, `machinelearning`, `nextjs`).


* **Example Request:**
```bash
curl -X GET "[https://skills.shortify.cc.cd/DSA/dsawithjava.json](https://skills.shortify.cc.cd/DSA/dsawithjava.json)"

```



## Category Folders

| Category Folder | URL-Encoded Path | Sample Endpoint |
| --- | --- | --- |
| `AI & ML` | `AI%20%26%20ML` | `/AI%20%26%20ML/machinelearning.json` |
| `Cyber Security` | `Cyber%20Security` | `/Cyber%20Security/cybersecurity.json` |
| `DSA` | `DSA` | `/DSA/dsawithjava.json` |
| `Data Science & Analytics` | `Data%20Science%20%26%20Analytics` | `/Data%20Science%20%26%20Analytics/sql.json` |
| `Design` | `Design` | `/Design/uiux.json` |
| `DevOps & Cloud` | `DevOps%20%26%20Cloud` | `/DevOps%20%26%20Cloud/devops.json` |
| `Finance` | `Finance` | `/Finance/financialmodelling.json` |
| `Marketing` | `Marketing` | `/Marketing/digitalmarketing.json` |
| `Software Development` | `Software%20Development` | `/Software%20Development/nextjs.json` |
| `Video Editing` | `Video%20Editing` | `/Video%20Editing/premierepro.json` |

## Data Schema & Formatting Standards

* **HLS Video Delivery:** Legacy `tpStreamId` identifiers have been replaced with absolute HLS playback URLs (`videoUrl`).
* **Consistent JSON Formatting:** All `.json` payloads are pretty-printed with a 4-space indentation for readability and diffing.
* **Normalized Durations:** `lectureLength` fields follow a consistent `HH:MM:SS` format across all courses and modules.
* **Dynamic Course Artwork:** `courses.json` maps each course entry to its corresponding `courseimage` asset path.
