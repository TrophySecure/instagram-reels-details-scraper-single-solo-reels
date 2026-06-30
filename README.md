[Instagram Reels Details Scraper Single Solo Reels](https://apify.com/alpha-scraper/instagram-reels-details-scraper-single-solo-reels?fpr=data)

# Instagram  Reels Details scraper Single / Solo Reels — Apify Actor 🎬

Scrapes metadata for Instagram **Reels / video posts** with a robust fallback proxy strategy so the actor works even when no proxy is supplied in the input.

This actor uses ....... under the hood to fetch post metadata and writes each scraped item to the Apify **Dataset** and the whole result array to the key-value store key `OUTPUT`.

---

## Instagram  Reels Details scraper — Features ✅

- Scrapes Instagram **Reels** (and single posts) by URL.
- Returns a compact, predictable output object for each input URL.
- Automatically uses an Apify `proxyConfiguration` if supplied in run input.
- **If no proxy is provided or Apify proxy config fails**, the actor will fall back to an embedded residential proxy string so runs succeed without user-provided proxy settings (you can opt to move this into an env var for safety).
- Supports optional IG authentication via  environment variables (used by Instaloader when provided).

---

## Instagram  Reels Details scraper — Output — fields returned 🔎

Each dataset item contains these keys (best-effort extraction):

- `original_url` — the input Reel URL.
- `id` — Instagram media id (string/number when available).
- `ownerFullName` — profile display name of the owner.
- `ownerUsername` — username / handle of owner.
- `ownerId` — numeric/string owner id if available.
- `description` — caption text.
- `likesCount` — likes (best-effort).
- `commentsCount` — comments count (best-effort).
- `videoViewCount` — view count for videos (if present).
- `upload_date` — ISO 8601 date/time when posted.
- `thumbnail_url` — main thumbnail/display URL.
- `duration` — video duration (seconds) if available.
- `resolution` — e.g. `1080x1920` when dimensions present.
- `type` — `video`, `image` or GraphQL typename if present.
- `hashtags` — list of hashtags parsed from caption.
- `mentions` — list of mentions parsed from caption.
- `formats` — list of available resources (images/videos) with objects like `{ "type": "video"|"image", "url": "...", "duration"?, "width"?, "height"? }`
- `_scraped_at` — UTC timestamp when the item was scraped (added by actor).
- `_source_index` — 1-based index of source in input order (added by actor).

The actor also pushes each item to the Dataset (one item per row) and writes the whole results array to the key-value store under key `OUTPUT`.

---

## Input (actor input JSON) ⚙️

Important fields:

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `startUrls` | `array<{url:string}> | string[]` | ✅ | — | One or more Instagram Reel/post URLs. Each item can be `{ "url": "..." }` or a plain string. |
| `proxyConfiguration` | `object` | ❌ | — | Apify proxy / custom proxy configuration. If omitted, the actor will try to create a default proxy configuration and — if that fails — fall back to the **embedded residential proxy**. |
| `IG_USER`, `IG_PASS` | environment variables (not JSON) | ❌ | — | Optional Instaloader login credentials used for authenticated requests. Set as env vars. |

### Example input : (Instagram  Reels Details scraper)

```
{
    
    "startUrls": [
        {
            "url": "https://www.instagram.com/reels/DT76DnyCR2t/"
        },
        {
            "url": "https://www.instagram.com/reels/DOQJO_SgROw/"
        }
    ]

    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyGroups": [
            "RESIDENTIAL"
        ]
    },
}
```

---

## Instagram  Reels Details scraper — Example output 📦

```
[
  {
    "original_url": "https://www.instagram.com/reels/DT76DnyCR2t/",
    "id": "3817900444698090925",
    "ownerFullName": "Syed Faizaan",
    "ownerUsername": "faizaans.eye",
    "ownerId": "63875963257",
    "description": "hehe 💀🎀\n.\n.\n.\n#foryou #explorepage✨ #dhaka #reelsinstagram #relatable",
    "likesCount": "3.3k",
    "commentsCount": "3",
    "videoViewCount": "31.7k",
    "upload_date": "2026-01-25T13:55:14",
    "thumbnail_url": "https://scontent-atl3-2.cdninstagram.com/v/t51.2885-15/621158448_17938359960131258_4956058730356244594_n.jpg?stp=dst-jpg_e15_tt6&_nc_ht=scontent-atl3-2.cdninstagram.com&_nc_cat=102&_nc_oc=Q6cZ2QEVGK4QIluHlNXNCX0QTXeHaTEXRmKuFZ9LF1IQMpYCCQV3yVCZrWHY2ObTPKpvifz9Ui5ViSdWH3plNVJ4QOoQ&_nc_ohc=S2UlWRqYoLUQ7kNvwHZFWxB&_nc_gid=4vEoccrqqhHA-7rEA3vhzA&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfvBbPBCFY4W2b9x5sqrQdm74Wr8kwSE34lgUYvKrYH_6g&oe=6984838D&_nc_sid=d885a2",
    "duration": "0:09",
    "resolution": "750x1333",
    "type": "GraphVideo",
    "hashtags": [
      "foryou",
      "explorepage",
      "dhaka",
      "reelsinstagram",
      "relatable"
    ],
    "mentions": [],
    "formats": [
      {
        "type": "image",
        "url": "https://scontent-atl3-2.cdninstagram.com/v/t51.2885-15/621158448_17938359960131258_4956058730356244594_n.jpg?stp=dst-jpg_e15_p640x640_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi43MjB4MTI4MC5zZHIuZjgyNzg3LmRlZmF1bHRfY292ZXJfZnJhbWUuYzIifQ&_nc_ht=scontent-atl3-2.cdninstagram.com&_nc_cat=102&_nc_oc=Q6cZ2QEVGK4QIluHlNXNCX0QTXeHaTEXRmKuFZ9LF1IQMpYCCQV3yVCZrWHY2ObTPKpvifz9Ui5ViSdWH3plNVJ4QOoQ&_nc_ohc=S2UlWRqYoLUQ7kNvwHZFWxB&_nc_gid=4vEoccrqqhHA-7rEA3vhzA&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfvwH6t5KT45MAX2NKNvGcyQ7J7r-RO23GqeSL_RYI3vMg&oe=6984838D&_nc_sid=d885a2",
        "width": 640,
        "height": 1137
      },
      {
        "type": "image",
        "url": "https://scontent-atl3-2.cdninstagram.com/v/t51.2885-15/621158448_17938359960131258_4956058730356244594_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi43MjB4MTI4MC5zZHIuZjgyNzg3LmRlZmF1bHRfY292ZXJfZnJhbWUuYzIifQ&_nc_ht=scontent-atl3-2.cdninstagram.com&_nc_cat=102&_nc_oc=Q6cZ2QEVGK4QIluHlNXNCX0QTXeHaTEXRmKuFZ9LF1IQMpYCCQV3yVCZrWHY2ObTPKpvifz9Ui5ViSdWH3plNVJ4QOoQ&_nc_ohc=S2UlWRqYoLUQ7kNvwHZFWxB&_nc_gid=4vEoccrqqhHA-7rEA3vhzA&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfvBbPBCFY4W2b9x5sqrQdm74Wr8kwSE34lgUYvKrYH_6g&oe=6984838D&_nc_sid=d885a2",
        "width": 750,
        "height": 1333
      },
      {
        "type": "video",
        "url": "https://scontent-atl3-1.cdninstagram.com/o1/v/t2/f2/m86/AQMS9LkEkXTbW2JmEvXxxFsrGmhiCQHtxCFlqALKmEJ8dNMhRmI-MY99dGi_WUK2IxtQXSDTfUKwzgTF-AqEzUzdlewI6A3dHvlCGZw.mp4?_nc_cat=106&_nc_sid=5e9851&_nc_ht=scontent-atl3-1.cdninstagram.com&_nc_ohc=jnYzk1QzjusQ7kNvwEwgnwr&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5JTlNUQUdSQU0uQ0xJUFMuQzMuNzIwLmRhc2hfYmFzZWxpbmVfMV92MSIsInhwdl9hc3NldF9pZCI6MTc5MzYwMjYwMDgxNTQzMzQsImFzc2V0X2FnZV9kYXlzIjo2LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6OSwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=4vEoccrqqhHA-7rEA3vhzA&_nc_zt=28&vs=4bd52ada30e0d6fe&_nc_vs=HBksFQIYUmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC8zMTQ3MkZGQUJBOTY2QkM1NjUzOThBQ0EzOUM0OEZCRl92aWRlb19kYXNoaW5pdC5tcDQVAALIARIAFQIYUWlnX3hwdl9wbGFjZW1lbnRfcGVybWFuZW50X3YyLzU0NERCQTY3QjgwRDJGRDE3MzZDMjY2MDBBNjVCQzg1X2F1ZGlvX2Rhc2hpbml0Lm1wNBUCAsgBEgAoABgAGwKIB3VzZV9vaWwBMRJwcm9ncmVzc2l2ZV9yZWNpcGUBMRUAACa8w6-uj67cPxUCKAJDMywXQCKZmZmZmZoYEmRhc2hfYmFzZWxpbmVfMV92MREAdf4HZeadAQA&oh=00_Afvlg-d6YbpGv4kZHwHeXEZ6NaIAotSyd6JrjhZwshPRSw&oe=6980AF07",
        "duration": 9.3
      }
    ],
    "_scraped_at": "2026-02-01T02:50:15.412384Z",
    "_source_index": 1,
    "proxyType": "residential"
  },
  {
    "original_url": "https://www.instagram.com/reels/DOQJO_SgROw/",
    "id": "3715510305028117424",
    "ownerFullName": "Omor Faruk Jisan",
    "ownerUsername": "heyimofj",
    "ownerId": "59088835705",
    "description": "Tag someone 😭🌷\n.\n.\n.\n#relatable #couple #reels",
    "likesCount": "31.9k",
    "commentsCount": "544",
    "videoViewCount": "0",
    "upload_date": "2025-09-06T07:23:27",
    "thumbnail_url": "https://instagram.fncl2-1.fna.fbcdn.net/v/t51.2885-15/542894350_1248808123685190_2675144480748477897_n.jpg?stp=dst-jpg_e15_tt6&_nc_ht=instagram.fncl2-1.fna.fbcdn.net&_nc_cat=106&_nc_oc=Q6cZ2QFeVWxDIOone6xTVNMgXTFRNcYOrgilu-9zEkpEZYQBA688yN30LBXyaqnuP8Wxj3g&_nc_ohc=1j0XxTYzTyAQ7kNvwGXiMo_&_nc_gid=SLGfEPwpI7BnvwNtnda1Ow&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfsdkZoTTt2NrS4CLtMxglZ9AqMR2L6JD5df-xUJpgZofg&oe=69849823&_nc_sid=d885a2",
    "duration": "0:08",
    "resolution": "640x1136",
    "type": "GraphVideo",
    "hashtags": [
      "relatable",
      "couple",
      "reels"
    ],
    "mentions": [],
    "formats": [
      {
        "type": "image",
        "url": "https://instagram.fncl2-1.fna.fbcdn.net/v/t51.2885-15/542894350_1248808123685190_2675144480748477897_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi42NDB4MTEzNi5zZHIuZjcxODc4LmRlZmF1bHRfY292ZXJfZnJhbWUuYzIifQ&_nc_ht=instagram.fncl2-1.fna.fbcdn.net&_nc_cat=106&_nc_oc=Q6cZ2QFeVWxDIOone6xTVNMgXTFRNcYOrgilu-9zEkpEZYQBA688yN30LBXyaqnuP8Wxj3g&_nc_ohc=1j0XxTYzTyAQ7kNvwGXiMo_&_nc_gid=SLGfEPwpI7BnvwNtnda1Ow&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfsdkZoTTt2NrS4CLtMxglZ9AqMR2L6JD5df-xUJpgZofg&oe=69849823&_nc_sid=d885a2",
        "width": 640,
        "height": 1136
      },
      {
        "type": "video",
        "url": "https://instagram.fncl2-1.fna.fbcdn.net/o1/v/t2/f2/m86/AQNBW5B_uDssyJ3bh6zdexgNJm0vvBNIGzgFjrXMhiRPc7MfK3xVkNfbgw0FyYdN_cpuWwT-cRx62Rz0bMyoronoYkFhdpkgq3c0SQI.mp4?_nc_cat=104&_nc_oc=AdnYIfSwzoRLjxjyG0SmOQxbIiuYXE1i3fbKf6Vch1czoT4rZCrApbhShnQklX4u7ZA&_nc_sid=5e9851&_nc_ht=instagram.fncl2-1.fna.fbcdn.net&_nc_ohc=n_qmE8TYLJEQ7kNvwE3cfFs&efg=eyJ2ZW5jb2RlX3RhZyI6Inhwdl9wcm9ncmVzc2l2ZS5JTlNUQUdSQU0uQ0xJUFMuQzMuNzIwLmRhc2hfYmFzZWxpbmVfMV92MSIsInhwdl9hc3NldF9pZCI6NzU4NTkyODcwMjg4MTgwLCJhc3NldF9hZ2VfZGF5cyI6MTQ3LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6OCwidXJsZ2VuX3NvdXJjZSI6Ind3dyJ9&ccb=17-1&_nc_gid=SLGfEPwpI7BnvwNtnda1Ow&_nc_zt=28&vs=a8585471b616a4dc&_nc_vs=HBksFQIYUmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC84QTQ4QzE2MDAxMjg5NDVFNURFNDU5ODQyMjIzOTlBM192aWRlb19kYXNoaW5pdC5tcDQVAALIARIAFQIYRmlnX3hwdl9yZWVsc19wZXJtYW5lbnRfc3JfcHJvZC83NzM2NjcxMjE5MTU4NzJfMjMxMDk4NjgzMzEyMTc2Njg4MS5tcDQVAgLIARIAKAAYABsCiAd1c2Vfb2lsATEScHJvZ3Jlc3NpdmVfcmVjaXBlATEVAAAm6KyAqfX72AIVAigCQzMsF0AgEOVgQYk3GBJkYXNoX2Jhc2VsaW5lXzFfdjERAHX-B2XmnQEA&oh=00_Afsmk1dqcAoV2IEe8LqHXUxMvCcvjzl3pOuotSBvL5CrsQ&oe=6980B1B9",
        "duration": 8.033
      }
    ],
    "_scraped_at": "2026-02-01T02:50:35.425817Z",
    "_source_index": 3,
    "proxyType": "unknown"
  }
]
```

---

# Here my another actors:

## Youtube Iteams:

- [🎶 Youtube Audio Downloader (Video/Shorts)](https://console.apify.com/actors/lTUPL4gmLTDNXBeWw/source)
- [Youtube Video Downloader Advanced](https://console.apify.com/actors/XOpQsUkgGZLGSCJd0/source)
- [Youtube Video Downloader ( Soundless )](https://console.apify.com/actors/gFsczW1QplIquv9eL/source)
- [Youtube Video Downloader](https://console.apify.com/actors/9kZQcUlHZRKp1ilZA/source)
- [Youtube Video Details Scraper](https://console.apify.com/actors/On4VfiWjGnT79clm1/source)
- [Youtube Transcript Ninja (Subtitles)](https://console.apify.com/actors/eWrsJHhdeEbVHChpX/source)
- [Youtube Thumbnails Downloader & Scraper](https://console.apify.com/actors/YShot3wkL0HJdRkD0/source)
- [Youtube Tags or Hashtags Scraper](https://console.apify.com/actors/O1FU99ID2ccR5wcS8/source)
- [Youtube Tags Scraper](https://console.apify.com/actors/1wVokAhQLbbeeFVfR/source)
- [Youtube Shorts Scraper lite](https://console.apify.com/actors/bOyWDt1IbXZsadWRp/source)
- [Youtube Shorts Downloader Pro](https://console.apify.com/actors/bN1AjNRMops81rGkg/source)
- [Youtube Shorts Comments Scraper](https://console.apify.com/actors/ON1C4qgHaEQEhhEmI/source)
- [Youtube Community Posts Scraper](https://console.apify.com/actors/X38E51BParHFNaCw1/source)
- [Youtube Channel Id Scraper Pro](https://console.apify.com/actors/2uuIEovgGHcYjEKyN/source)
- [Youtube Video Transcript  Scraper ( Subtitles )](https://console.apify.com/actors/IEmSN6FkNn0tw10BA/source)
- [Youtube Video Comments Scraper](https://console.apify.com/actors/URh4zBT1aesfE8QKc/source)
- [Youtube Shorts Scraper  Pro](https://console.apify.com/actors/G4McyHJJzc2TbUSo6/source)
- [Youtube Shorts Scraper](https://console.apify.com/actors/XP0WgKweF1M83FnmR/source)
- [Youtube Channel Scraper](https://console.apify.com/actors/ufMZfwMgyHeaoDdAd/source)
- [YouTube Video Description Extractor](https://console.apify.com/actors/Xqae3CmxqT3HfHaJ5/source)
- [YouTube Hashtag Scraper](https://console.apify.com/actors/d4bYqQ0LWuczEgumx/source)
- [YouTube Description Scraper pro](https://console.apify.com/actors/OVymx0bku0C8gowB0/source)
- [YouTube Comments Scraper | Pay Per Result](https://console.apify.com/actors/ict6AecoJ85T4RthZ/source)
- [YouTube Channel ID Scraper](https://console.apify.com/actors/P9XlG8ylMGqfoelOg/source)

## Tiktok Iteams:

- [Tiktok Video Downloader](https://console.apify.com/actors/dlyQGIrqOracdqOeb/source)
- [Tiktok Video Details Scraper Pro](https://console.apify.com/actors/kZMMAHBehLOdG2FBb/source)
- [Tiktok Profile Scraper](https://console.apify.com/actors/C9mdCvPs7mDV8AYdd/source)
- [TikTok Video Scraper](https://console.apify.com/actors/7NjipRJbS73X9Io90/source)
- [TikTok Profile Videos Scraper](https://console.apify.com/actors/F6ar6Hu5STLp5mdAf/source)
- [TikTok Profile Scraper pro](https://console.apify.com/actors/3fmkMmoCBQ4SBIIAN/source)
- [TikTok Audio Downloader 🎵](https://console.apify.com/actors/jHipu7fQihSVhBE3x/source)

## Snapchat Iteams:

- [Snapchat Video Downloader (Spotlight )](https://console.apify.com/actors/yKz99HNmn4AgmhPOf/source)
- [Snapchat Video  Details Scraper (Spotlight)](https://console.apify.com/actors/fyV48EkRqcNoeq2kH/source)
- [Snapchat Followers Scraper](https://console.apify.com/actors/PxBiNYw0mgZOagGyD/source)
- [Snapchat Profile     Scraper](https://console.apify.com/actors/siCUsZdm6xmc3g7HF/source)
- [Snapchat Profile Scraper  Mini](https://console.apify.com/actors/qhkQO51Cv6iHJxdAs/source)

## Instagram Iteams:

- [Instagram video Downloader + Scraper](https://console.apify.com/actors/zIpixF6ZjlbelQDrY/source)
- [Instagram Video Downloader (Soundlss)](https://console.apify.com/actors/QQkJuhIQp4pexakls/source)
- [Instagram Thumbnail Scraper Video & Reels](https://console.apify.com/actors/z8JOosBY8hlqiUthl/source)
- [Instagram Reels  Downloader](https://console.apify.com/actors/VRbovYCWXTZXuVaN2/source)
- [Instagram Profile URL to Username Converter & Extractor](https://console.apify.com/actors/FOApkedA1VuG6ncno/source)
- [Instagram Profile Scraper](https://console.apify.com/actors/5dvorBkg7ccX95wAg/source)
- [Instagram Post Videos Downloader](https://console.apify.com/actors/h95ZexZ0ifOX4JEYQ/source)
- [Instagram Followers Scraper](https://console.apify.com/actors/c55pdH9mCE02sj7Dg/source)
- [Instagram Audio Downloader](https://console.apify.com/actors/MQRNuEHUqKreEi8gI/source)
- [Instagram Video Scraper + Downloader](https://console.apify.com/actors/63Z5eSy3IxgdIEYOX/source)
- [Instagram Video  scraper Advanced](https://console.apify.com/actors/79ng2nukXLzUn0aWg/source)
- [Instagram Video Details  scraper](https://console.apify.com/actors/VLyBXSwQpHTFwUcds/source)
- [Instagram Reels Details scraper](https://console.apify.com/actors/oGR3xfeXTuIirhdlZ/source)
- [Instagram Followers Scraper Pro](https://console.apify.com/actors/MqW3EtUZXm6OHdvcI/source)

## Facebook Iteams:

- [Facebook reels Downloader  (Separate audio or video)](https://console.apify.com/actors/nuvIRaMeRIzz3cfxK/source)
- [Facebook Video Downloader advanced](https://console.apify.com/actors/2SU8ZuABbAVFNKMZa/source)
- [Facebook Video Details Scraper Advanced](https://console.apify.com/actors/umYouAXm92472jIdY/source)
- [Facebook Video Details Scraper](https://console.apify.com/actors/cQi4k63arffL6Cn0m/source)
- [Facebook Transcript & Subtitle scraper](https://console.apify.com/actors/hMNe1QYDOtcTc95qI/source)
- [Facebook Thumbnail Downloader Video & Reels](https://console.apify.com/actors/9SmYiqGTUia29Yd1Y/source)
- [Facebook Reels Downloader Advanced](https://console.apify.com/actors/3Zdnp9TnvltdoC44T/source)
- [Facebook Reels Details Scraper  Best and  Affordable](https://console.apify.com/actors/nuzr418MKJltywrCh/source)
- [Facebook Reels Details Scraper](https://console.apify.com/actors/OGBA89e5Ki6Y5amko/source)
- [Facebook Page Details Scraper](https://console.apify.com/actors/PL9nP9BrKDSsKwSZF/source)
- [Facebook Audio Downloader](https://console.apify.com/actors/uVrcf4OJ9VW8iCybQ/source)

## Amazon Iteams:

- [Amazon Search Scraper](https://console.apify.com/actors/YcgJR1WP1cHJhHzvH/source)
- [Amazon Product Details Scraper](https://console.apify.com/actors/1twpltijc10KFaVeb/source)