# Y Combinator Founders Scraper

A powerful tool to collect and structure detailed information about Y Combinator founders in a clean, searchable format. It helps users quickly discover founder profiles, company associations, and industry backgrounds from one of the world’s most influential startup ecosystems.

Designed for accuracy and flexibility, this project enables filtered access to founder data for research, analysis, and business intelligence use cases.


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
  If you are looking for <strong>y-combinator-founders</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project retrieves structured founder profiles associated with Y Combinator and outputs them as a clean dataset.
It solves the problem of fragmented founder information by centralizing key identity, company, and industry details.
It is ideal for researchers, investors, analysts, and startup ecosystem builders.

### Founder Intelligence Dataset

- Collects individual founder profiles with rich metadata
- Supports flexible filtering by name and company
- Outputs normalized, analysis-ready data
- Suitable for automation, research, and analytics workflows

## Features

| Feature | Description |
|----------|-------------|
| Founder Filtering | Filter founders by first name, last name, or company name. |
| Limit Control | Restrict the number of returned founder profiles. |
| Rich Profiles | Includes names, companies, industries, batches, and tags. |
| Structured Output | Returns clean, consistent records ready for analysis. |
| Scalable Design | Handles small queries as well as large founder datasets. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the founder. |
| firstName | Founder’s first name. |
| lastName | Founder’s last name. |
| fullName | Combined full name of the founder. |
| currentCompany | Current company affiliation, if available. |
| hackerNewsId | Associated Hacker News username. |
| avatarThumb | URL to the founder’s profile image. |
| currentTitle | Current professional title, if available. |
| companySlug | Identifier for the founder’s primary company. |
| topCompany | Indicates association with a top-ranked company. |
| allCompaniesText | Text list of all associated companies. |
| industries | List of industries the founder has worked in. |
| parentIndustries | High-level industry categories. |
| subIndustries | Detailed industry classifications. |
| currentRegion | Geographic region of activity. |
| titles | Historical or current titles held. |
| batches | Y Combinator batch participation. |
| tags | Metadata tags associated with the profile. |

---

## Example Output

    [
      {
        "id": 585,
        "firstName": "Sam",
        "lastName": "Altman",
        "fullName": "Sam Altman",
        "currentCompany": null,
        "hackerNewsId": "sama",
        "avatarThumb": "https://bookface-images.s3.amazonaws.com/avatars/53d3aaf413bcd879484bbe18904199aeddfbaa1d.jpg",
        "currentTitle": null,
        "companySlug": "loopt",
        "topCompany": false,
        "allCompaniesText": "Y Combinator, Loopt",
        "industries": ["Consumer", "Social"],
        "parentIndustries": ["Consumer"],
        "subIndustries": ["Consumer -> Social"],
        "currentRegion": "Unspecified",
        "titles": [],
        "batches": ["S05"],
        "tags": ["ycdc_public"]
      }
    ]

---

## Directory Structure Tree

    🎉 Y Combinator Founders/
    ├── src/
    │   ├── main.py
    │   ├── filters/
    │   │   ├── name_filter.py
    │   │   └── company_filter.py
    │   ├── models/
    │   │   └── founder.py
    │   ├── utils/
    │   │   └── validators.py
    │   └── output/
    │       └── dataset_writer.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Startup investors** use it to identify founders and analyze their industry backgrounds for deal sourcing.
- **Market researchers** use it to study trends across Y Combinator batches and sectors.
- **Recruiters** use it to discover experienced founders for advisory or leadership roles.
- **Founders** use it to research peers and understand ecosystem dynamics.
- **Analysts** use it to build structured founder datasets for reports and dashboards.

---

## FAQs

**How do I filter founders by name or company?**
You can provide filter values for founder names or company names, and the system will return only matching profiles.

**Is there a limit to how many founders can be returned?**
Yes, you can define a numeric limit to control the maximum number of profiles returned in a single run.

**What format is the output data in?**
All data is returned in a structured JSON format, making it easy to integrate with databases or analytics tools.

**Can this be integrated into automated workflows?**
Yes, the project is designed to work well in automated data pipelines and scheduled jobs.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of founder profiles per run with consistent response times.

**Reliability Metric:** Maintains a high success rate with stable filtering and data extraction.

**Efficiency Metric:** Optimized data handling ensures low memory usage even on larger datasets.

**Quality Metric:** Outputs complete, normalized founder records with minimal missing fields.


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
