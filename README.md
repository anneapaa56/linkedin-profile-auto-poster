<div align="center">

# LinkedIn Profile Poster

**A Python-powered LinkedIn Profile Poster that runs an Apify Actor, collects the available results, and exports the returned dataset to a JSON file.**

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Apify](https://img.shields.io/badge/Powered%20by-Apify-00C4B3?logo=apify&logoColor=white)
![Output](https://img.shields.io/badge/Output-JSON-brightgreen)

</div>

## Overview

This project is a Python wrapper for the [bhansalisoft/linkedin-profile-poster](https://apify.com/bhansalisoft/linkedin-profile-poster) Apify Actor. **This Actor is an automation tool that posts messages to a LinkedIn profile; it is not a scraper.** The wrapper reads a message list and cookie array from local JSON files, runs the Actor, and saves any dataset records returned by the run to JSON.

### Features

- Run the [bhansalisoft/linkedin-profile-poster](https://apify.com/bhansalisoft/linkedin-profile-poster) Apify Actor.
- Pass multiple messages through a JSON file; the Actor documentation says it selects a random unique message from the list.
- Load the required LinkedIn cookie array from a local JSON file.
- Wait for the automation Actor run to finish.
- Save any returned dataset items to a UTF-8 JSON file.

## Requirements

- Python 3.9 or later
- An Apify account
- An Apify API token
- Access to the `bhansalisoft/linkedin-profile-poster` Actor

## Installation

Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/linkedin_profile_poster.git
cd linkedin_profile_poster
```

Install the dependency:

```bash
pip install -r requirements.txt
```

## Configure your Apify API token

Create an API token in your Apify account and set it as an environment variable. Do not commit your token to GitHub.

**Windows Command Prompt**

```cmd
set APIFY_API_TOKEN=YOUR_APIFY_API_TOKEN
```

**Windows PowerShell**

```powershell
$env:APIFY_API_TOKEN="YOUR_APIFY_API_TOKEN"
```

**Linux / macOS**

```bash
export APIFY_API_TOKEN="YOUR_APIFY_API_TOKEN"
```

## Usage

### Command-line usage

```bash
python linkedin_profile_poster.py --messages-file messages.json --cookies-file cookies.json
```

Additional example:

```bash
python linkedin_profile_poster.py --messages-file messages.json --cookies-file cookies.json --output post_results.json
```

### Command-line parameters

| Parameter | Required | Default | Description |
|---|---:|---|---|
| `--messages-file` | Yes | `—` | JSON file containing an array of message strings, passed as `Message`. |
| `--cookies-file` | Yes | `—` | JSON file containing the cookie array, passed as `Cookies`. |
| `--output` | No | `Generated filename` | JSON path for any dataset records returned by the Actor. |

## Use as a Python module

You can import the scraper class into another Python application:

```python
import os
from linkedin_profile_poster import LinkedInProfilePoster

poster = LinkedInProfilePoster(os.environ["APIFY_API_TOKEN"])
result = poster.scrape(
    messages=["Approved post message one", "Approved post message two"],
    cookies=your_cookie_array,
    output_file="post_results.json"
)
print(result["total_records"], result["output_file"])
```

## Actor input

The Python wrapper sends the following input to the Apify Actor:

```json
{
    "Message": [
        "Example post message one",
        "Example post message two"
    ],
    "Cookies": [
        {
            "name": "li_at",
            "value": "REPLACE_WITH_YOUR_OWN_COOKIE",
            "domain": ".linkedin.com",
            "path": "/"
        }
    ]
}
```

The values are configurable through the scraper parameters. This Actor can publish content to LinkedIn. Only run it when you are authorized to post from the account represented by the supplied cookies. Store cookie files securely; never commit them to GitHub.

## JSON output

After the Actor finishes, the script downloads the dataset items and writes them to a JSON file.

Example structure (illustrative only; actual fields depend on the Actor's dataset):

```json
[
    {
        "status": "Illustrative only; actual Actor output depends on the run."
    }
]
```

The output file preserves the records returned by the Actor. The script does not impose a fixed output schema or rename the Actor's fields.

## Return value

When called as a Python function, `scrape()` returns a dictionary with this structure:

```json
{
    "success": true,
    "run_id": "APIFY_RUN_ID",
    "run_status": "SUCCEEDED",
    "dataset_id": "APIFY_DATASET_ID",
    "dataset_url": "https://console.apify.com/storage/datasets/APIFY_DATASET_ID",
    "total_records": 1,
    "output_file": "/absolute/path/results.json",
    "data": []
}
```

- `success`: Whether the run completed successfully and the result file was written.
- `run_id`: Apify run identifier.
- `run_status`: Status returned by Apify.
- `dataset_id`: Apify default dataset identifier, if provided.
- `dataset_url`: Link to the dataset, if provided.
- `total_records`: Number of dataset records retrieved.
- `output_file`: Absolute path to the saved JSON file.
- `data`: Dataset records returned by the Actor.

## How it works

1. Read the Apify API token from the environment.
2. Build the Actor input using the supplied parameters.
3. Start the `bhansalisoft/linkedin-profile-poster` Actor and wait for it to finish.
4. Get the run's default dataset ID, if available.
5. Retrieve the dataset items.
6. Save all retrieved items to the requested JSON file.

## Troubleshooting

**Missing API token**

Make sure `APIFY_API_TOKEN` is set in the terminal or environment where the script is running.

**Actor run failed**

Check the Actor run in the [Apify Console](https://console.apify.com/) for its status, logs, and input validation errors.

**No dataset ID returned**

The script writes an empty JSON array if the run has no default dataset. Check the Actor run status and logs in Apify Console.

**Empty JSON output**

An empty array means no dataset items were returned. Verify the input parameters and review the Actor run logs.

**Permission or Actor access error**

Confirm that your Apify account can access the Actor and that your API token is valid.


### Create the input JSON files

`messages.json`:

```json
[
  "Your first approved LinkedIn post message",
  "Your second approved LinkedIn post message"
]
```

`cookies.json` must contain the cookie array required by the Actor. Keep the real cookie values private and never commit this file to GitHub. A placeholder structure is shown below:

```json
[
  {
    "name": "li_at",
    "value": "REPLACE_WITH_YOUR_OWN_COOKIE",
    "domain": ".linkedin.com",
    "path": "/"
  }
]
```

**Posting warning:** Running this Actor can publish content to the LinkedIn account represented by the cookies. Review the messages and account authorization before running it. The JSON output contains any dataset records returned by the Actor; it is not a guarantee that a post was successfully published.

## Responsible use

Use this tool only for lawful purposes and data you are authorized to access. Review LinkedIn's terms, Apify's terms, applicable privacy and data-protection laws, and your organization's data-handling requirements. Do not use the tool to access private data or bypass access controls. Protect personal data and credentials, including cookies, and use them only for permitted purposes.

## Apify Actor

This Python project uses:

[bhansalisoft/linkedin-profile-poster](https://apify.com/bhansalisoft/linkedin-profile-poster)

For Actor-specific input options, output fields, and usage limits, refer to the Actor page.

## License

Add the license that applies to this repository. If you choose the MIT License, include the full MIT License text in a `LICENSE` file.
