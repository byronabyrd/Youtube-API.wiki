Welcome to the Youtube-API wiki!

# Youtube Data Analyzer

This project is a data analysis tool for YouTube. It uses Google's YouTube Data API v3 to fetch details about channels and videos on YouTube. The data fetched includes details such as channel IDs, video IDs, video titles, upload dates, view counts, like counts, and comment counts. The tool saves this data in a PostgreSQL database for further analysis.

# Table of Contents
- [Project Title](#project-title)
- [Description](#description)
- [Installation](#installation)
- [Usage](#usage)
- [Data](#data)
- [Contributing](#contributing)
- [License](#license)

# Installation
1. Clone this repository to your local machine.
2. Install the necessary Python packages by running `pip install google-api-python-client google-auth google-auth-httplib2 google-auth-oauthlib google-auth-httplib2 google-auth-oauthlib requests pandas psycopg2 sqlalchemy`.

# Usage
Before running the script, make sure to set up the following environment variables:
- `API_KEY`: your Google API key
- `DB_NAME`: your PostgreSQL database name
- `DB_USERNAME`: your PostgreSQL username
- `DB_PASSWORD`: your PostgreSQL password
- `DB_HOST`: your PostgreSQL host
- `DB_PORT`: your PostgreSQL port

You will also need to have a running PostgreSQL server. 

To run the script, simply run `python script_name.py` in your terminal.

# Data
The data being analyzed is from the YouTube Data API v3. It includes details about channels and videos, such as:
- Channel IDs and user names
- Video IDs, channel IDs they belong to, video titles, upload dates
- View counts, like counts, and comment counts for each video

The data is stored in a PostgreSQL database. Two tables are used to store the data: 'channels' and 'videos'.

# Contributing
Please open an issue to discuss any changes you would like to propose. If you'd like to contribute directly, please make a pull request.

# License
This project is licensed under the MIT License - see the LICENSE file for details.
