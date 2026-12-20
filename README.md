# Vertical video ad specs 2026

A free cheat sheet for vertical video ads on TikTok, Instagram, Facebook, YouTube Shorts, Snapchat, Pinterest and AppLovin. Every value comes from the platform's own help or spec page, linked below. Where a platform doesn't state a value, this sheet says "not stated" instead of guessing.

Last checked: December 1, 2026. Platforms change these pages often, so check the linked source before a big launch.

Maintained by [Profa](https://getprofa.com), with one page per placement at [getprofa.com/specs](https://getprofa.com/specs).

## Quick comparison

| Placement | Ratio | Resolution | Length | Max file size |
|---|---|---|---|---|
| TikTok In-Feed (auction) | 9:16 recommended | from 540 x 960 | up to 10 min | 500 MB |
| TikTok Spark Ads | any (organic post) | as posted | up to 10 min | not stated |
| Instagram Reels | 9:16 | 1440 x 2560 recommended | 0 s to 15 min | 4 GB |
| Instagram Stories | 9:16 | 1440 x 2560 recommended | 1 s to 60 min | 4 GB |
| Facebook Reels | 9:16 recommended | 1440 x 2560 recommended | no maximum | 4 GB |
| Facebook Feed | 4:5 recommended | 1440 x 1800 recommended | 1 s to 241 min | 4 GB |
| YouTube Shorts | 9:16 | 1080 x 1920 | up to 3 min, first 60 s play in the feed | under 256 GB |
| Snapchat | 9:16 | from 720 x 1280 | 3 to 180 s | 1 GB |
| Pinterest | 1:1, 2:3, 4:5 or 9:16 | not stated | 4 s to 15 min | 2 GB |
| AppLovin | 9:16 | at least 1080 x 1920 recommended | up to 60 s | 1 GB |

## Safe zones

Keep text, logos and the product away from the edges, where the platform puts its buttons and captions.

| Placement | Keep free | On a 1080 x 1920 canvas |
|---|---|---|
| Instagram Reels, Instagram Stories, Facebook Reels | 14% top, 35% bottom, 6% each side | about 269 px top, 672 px bottom, 65 px each side |
| Meta Reels with a disclaimer | 40% bottom | 768 px bottom |
| TikTok In-Feed | depends on caption length and add-ons | TikTok offers downloadable safe zone files |
| YouTube Shorts | not stated | not stated |

The pixel values are our own arithmetic from Meta's percentages, rounded.

## Length

| Placement | What the platform recommends |
|---|---|
| TikTok In-Feed (auction) | 21 to 34 seconds performs best for most ads |
| TikTok Reach & Frequency | 9 to 15 seconds |
| YouTube Shorts | under 60 seconds, 10 to 30 seconds for action-oriented ads |
| Instagram and Facebook Reels | no recommended length |
| Pinterest | 6 to 15 seconds |

If one script has to serve every placement, make a 15-second cut and a 30-second cut.

## Export checklist for one vertical file

```text
Canvas ......... 1080 x 1920 (9:16), or 1440 x 2560 for Meta
Codec .......... H.264, fixed frame rate, progressive scan
Audio .......... stereo AAC, 128 kbps or more
Container ...... MP4
Text ........... inside the safe zone (14% top, 35% bottom, 6% sides)
Captions ....... burned in (Facebook Reels does not auto caption ads)
Music .......... no licensed music on Meta Reels, TikTok Commercial Music Library only
AI label ....... switch it on if an AI actor or AI voice is in the ad
```

## AI labels

| Platform | What to do |
|---|---|
| TikTok | Turn on "This ad contains AI-generated content" in Ads Manager when the video is completely or significantly made with AI |
| Meta | Meta adds an "AI info" label to most ads made or edited with AI tools. Political and social issue ads need your own disclosure |
| YouTube | Choose "Yes" under AI use in YouTube Studio for realistic AI content. Google Ads has a separate AI label setting for ads |

More detail: [AI labels for ads on Meta, TikTok and YouTube](https://getprofa.com/guides/ai-ad-disclosure-meta-tiktok-youtube).

## Sources

All read on December 1, 2026, except where noted.

- TikTok: [Auction In-Feed Ads](https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads), [Video ads specifications](https://ads.tiktok.com/help/article/video-ads-specifications), [Reservation In-Feed specs](https://ads.tiktok.com/help/article/tiktok-reservation-in-feed-ads-reach-frequency), [About Spark Ads](https://ads.tiktok.com/help/article/spark-ads), [Video advertising guide](https://ads.tiktok.com/business/en/guides/video-advertising-guide) (read December 16, 2026)
- Meta: [Instagram Reels specs](https://www.facebook.com/business/ads-guide/update/video/instagram-reels), [Instagram Stories specs](https://www.facebook.com/business/ads-guide/update/video/instagram-story), [Facebook Reels specs](https://www.facebook.com/business/ads-guide/update/video/facebook-facebook-reels), [Facebook Feed specs](https://www.facebook.com/business/ads-guide/update/video/facebook-feed), [Text overlays and the safe zone](https://www.facebook.com/business/help/980593475366490)
- YouTube: [Shorts ads asset specs](https://support.google.com/google-ads/answer/16041697), [Video ads specs](https://support.google.com/google-ads/answer/17091270)
- Snapchat: [Single image or video specs](https://businesshelp.snapchat.com/s/article/top-snap-specs), [Safe zones](https://businesshelp.snapchat.com/s/article/safe-zones)
- Pinterest: [Ad specs](https://help.pinterest.com/en/business/article/pinterest-product-specs)
- AppLovin: [Creative specs and guidelines](https://support.applovin.com/en/growth/promoting-your-apps/creatives/best-practices-and-guidelines)

## Contributing

Found a value that changed? Open an issue or a pull request with the link to the platform's page.

## License

Text and tables under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use them anywhere, with a link back.

---

Made by [Profa](https://getprofa.com), which turns a website or App Store link into a vertical UGC-style video ad.
