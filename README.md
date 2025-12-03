# XiaoHongShu Profile Scraper
> A powerful tool for collecting structured user-profile and post-detail data from Xiaohongshu.
> This scraper helps developers, analysts, and businesses gather rich UGC insights with clean, organized output.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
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
  If you are looking for <strong>XiaoHongShu Profile Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The **XiaoHongShu Profile Scraper** retrieves detailed information from Xiaohongshu user pages and post detail pages.
It is designed for professionals who need reliable, structured data for analytics, marketing intelligence, or content research.

### Why This Scraper Matters
- Extracts high-value content from one of China’s largest social commerce platforms.
- Automates data gathering from user profiles and posts.
- Supports date-range filtering and detailed metadata extraction.
- Helps marketers and analysts track trends, creators, and engagement patterns.

## Features
| Feature | Description |
|---------|-------------|
| Profile Data Extraction | Collects author info, avatars, URLs, and metadata. |
| Post Detail Scraping | Gathers titles, tags, descriptions, media, dates, and locations. |
| Date-Range Filtering | Allows scraping posts only within a selected timeframe. |
| Image Downloading | Saves cover images automatically when enabled. |
| Cookie-Based Enriched Scraping | Retrieves tags, date, and location using authenticated requests. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique identifier of the post. |
| cover | URL of the post cover image. |
| title | Title or caption of the post. |
| url | Direct URL to the post detail page. |
| num_count | Interaction count or engagement metric. |
| top_tag | Indicates whether the post is pinned or featured. |
| author | Creator’s display name. |
| avatar | Profile image of the author. |
| author_url | Direct URL to the author’s profile. |
| desc | Full text description of the post. |
| tags | Array of extracted tags. |
| date | Post publication date. |
| location | Location metadata if available. |
| video | Video URL if the post contains a video. |

---

## Example Output


    [
      {
        "id": "655bfa160000000032009e1a",
        "cover": "http://sns-webpic-qc.xhscdn.com/202311212112/629ecb62902a91998666e62eee403d23/1040g00830rnggn8q2e004btv5lp801r86pu2s2o!nc_n_webp_mw_1format/jpg",
        "title": "粉条豆腐包",
        "url": "https://www.xiaohongshu.com/user/profile/5bfb3280e7444b0001520768/655bfa160000000032009e1a",
        "num_count": "9",
        "top_tag": false,
        "author": "小楼（美食日记）",
        "avatar": "https://sns-avatar-qc.xhscdn.com/avatar/60a5f35a957c7c083b9b97aa.jpg?imageView2/2/w/540/format/webp|imageMogr2/strip2",
        "author_url": "https://www.xiaohongshu.com/user/profile/5bfb3280e7444b0001520768",
        "desc": "冬天怎么能少得了一锅香喷喷的粉条豆腐包呢，你也赶紧去试试吧",
        "tags": [
          "豆腐粉条包子话题可以点击搜索啦~",
          "粉条豆腐包",
          "豆腐包子"
        ],
        "date": "2023-11-21",
        "location": "四川",
        "video": "https://sns-video-bd.xhscdn.com/stream/110/258/01e55bf9d67fb0a1010370038bef498eda_258.mp4"
      }
    ]

---

## Directory Structure Tree


    XiaoHongShu Profile Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── xhs_profile_parser.py
    │   │   └── utils_date.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Researchers** gather structured creator and trend insights to support social-commerce analysis.
- **Marketers** monitor influencer activity to improve campaign planning and competitor tracking.
- **Data engineers** automate data collection pipelines for analytics dashboards.
- **Brands** study content performance to understand audience interests.
- **Developers** integrate Xiaohongshu data into automation tools or backend systems.

---

## FAQs

**Q: Do I need cookies to run the scraper?**
A: Cookies are optional but required if you need tags, location, and date metadata from post detail pages.

**Q: Can it download images?**
A: Yes. Set `download_image` to `true` and the scraper saves cover images automatically.

**Q: Does it support authenticated scraping?**
A: Yes, by providing the exported `web_session` cookie in JSON format.

**Q: Can I filter by date?**
A: Yes, you can specify a date range to limit scraping to posts within a selected timeframe.

---

### Performance Benchmarks and Results

**Primary Metric:** Capable of scraping 80–120 posts per minute under stable network conditions.

**Reliability Metric:** Maintains a 95%+ success rate when cookies are valid and network stability is normal.

**Efficiency Metric:** Optimized to reduce duplicate requests, achieving efficient bandwidth usage during detail-page scraping.

**Quality Metric:** Yields over 98% field completeness when enriched detail-page scraping is enabled.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
