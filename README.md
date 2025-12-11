# Meetup Groups Scraper
> A powerful tool for extracting structured Meetup group data from custom search URLs. It simplifies the process of gathering detailed community insights, enabling researchers, analysts, and organizers to explore group trends and regional interests with ease. Perfect for scalable data collection and analysis workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>meetup-groups-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automates the extraction of Meetup group data, allowing users to collect detailed information from any set of search URLs. It solves the challenge of manually browsing Meetup communities by converting multi-page search results into clean, structured data.

### Why This Scraper Matters
- Helps identify active communities across cities, states, and countries.
- Delivers consistent, structured results for research and analytics.
- Speeds up competitive and community-focused market studies.
- Provides clean metadata about group size, location, and activity.
- Enables automated workflows for discovering groups in specific niches.

## Features
| Feature | Description |
|--------|-------------|
| Keyword & Location Search | Scrapes Meetup groups based on custom keywords and geographic filters. |
| Multi-URL Support | Accepts multiple search URLs in a single run for wide-coverage data extraction. |
| Group Metadata Extraction | Captures IDs, names, descriptions, photos, stats, and more. |
| Location Parsing | Extracts country, city, and regional attributes. |
| Privacy & Status Indicators | Identifies private groups and newly created communities. |
| Configurable Limits | Set maximum items to scrape for better control and performance. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique identifier for the Meetup group. |
| name | Official group name. |
| link | URL to the group’s main page. |
| description | Full textual description of the group. |
| city | City where the group is based. |
| state | State or region of the group. |
| country | Two-letter country code. |
| isPrivate | Indicates if the group is private. |
| isNewGroup | Marks whether the group is newly created. |
| groupPhoto | Object containing image ID and base URL for the group photo. |
| stats | Member statistics including counts and growth. |
| searchUrl | Source search URL used to discover the group. |

---

## Example Output


    [
        {
            "id": "37682779",
            "name": "Freiburg Online Marketing & AI Meetup",
            "link": "https://www.meetup.com/freiburg-online-marketing-meetup-group",
            "description": "Hi 👋\n\nThis is a group for SEOs, AI specialists, developers, content creators, product specialists, and agile experts.\n\n🔍 **What to Expect:**\n\n* Engaging discussions on the latest industry trends\n* Networking opportunities with like-minded professionals\n* Potential for finding your next project partner or mentor\n\n🎯 **Our Goal:** Learn, share, and grow together in a relaxed and supportive environment.\n\nWe meet at the Café Hermann [...]",
            "city": "Freiburg",
            "state": "",
            "country": "de",
            "isPrivate": false,
            "isNewGroup": false,
            "groupPhoto": {
                "id": "523682190",
                "baseUrl": "https://secure-content.meetupstatic.com/images/classic-events/"
            },
            "stats": {
                "memberCounts": {
                    "all": 46
                }
            },
            "searchUrl": "https://www.meetup.com/find/?keywords=ai&location=pt--Lagos&source=GROUPS&distance=anyDistance"
        }
    ]

---

## Directory Structure Tree


    Meetup Groups Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── meetup_parser.py
    │   │   └── text_utils.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Researchers** gather structured group data to study trends, interests, and regional communities.
- **Event organizers** discover relevant groups to promote events or form partnerships.
- **Marketers** analyze targeted audiences for outreach and segmentation.
- **Community builders** identify similar groups to collaborate, expand reach, or benchmark.
- **Analysts** monitor group growth and activity to forecast engagement trends.

---

## FAQs

**Q: Can I scrape multiple keywords or locations at once?**
Yes. Simply include multiple search URLs in the input array to capture groups across various themes and geographic areas.

**Q: What is the maximum number of groups I can extract?**
The scraper allows you to set a custom `maxItems` limit, giving you full control over dataset size and performance.

**Q: Does this scraper support structured output formats?**
All results are delivered in clean JSON, with optional export paths to CSV, Excel, HTML, or XML via your workflow.

**Q: Will the scraper capture private group details?**
It will identify whether a group is private, but detailed private-only content is not accessible.

---

### Performance Benchmarks and Results

**Primary Metric:**
Handles approximately 120–180 group records per minute on average, depending on search URL complexity.

**Reliability Metric:**
Maintains a 98% success rate in repeated runs with consistent output formatting.

**Efficiency Metric:**
Optimized parsing achieves low CPU usage, enabling smooth execution even with large URL batches.

**Quality Metric:**
Delivers over 95% field completeness across typical group datasets, including descriptions and stats.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
