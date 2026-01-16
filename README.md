# Growth Marketing Transcripts

A curated collection of transcripts from the **most valuable growth marketing YouTube videos**, organized for easy use with AI coding assistants, research, and learning.

## About This Repository

This repository contains transcripts from top growth marketing experts including:
- **Y Combinator** - Startup growth fundamentals
- **Neil Patel** - SEO & digital marketing strategies
- **HubSpot Marketing** - Inbound marketing & automation
- **Lenny's Podcast** - Product-led growth insights
- **Noah Kagan** - Marketing experiments & growth tactics

## Repository Structure

```
growth-marketing-transcripts/
├── episodes/           # Individual video transcripts
│   ├── video-title-1/
│   │   └── transcript.md
│   ├── video-title-2/
│   │   └── transcript.md
│   └── ...
├── scripts/            # Automation scripts
│   └── download-transcripts.sh
└── README.md
```

## Transcript Format

Each transcript is stored in a separate folder under `episodes/` and includes:

### YAML Frontmatter
Every `transcript.md` file begins with structured metadata:

```yaml
---
title: "Video Title"
youtube_url: https://www.youtube.com/watch?v=VIDEO_ID
video_id: VIDEO_ID
channel: Channel Name
duration: MM:SS
view_count: 1234567
author: "Expert Name"
topics:
  - growth marketing
  - SEO
  - conversion optimization
---
```

### Full Text Transcript
Following the frontmatter is the complete video transcript, extracted from YouTube subtitles.

## Quick Start

### Browse Episodes
Navigate to the [`episodes/`](episodes/) directory to see all available transcripts.

### Search Transcripts
Use `grep` to search across all transcripts:

```bash
# Find all mentions of "product-market fit"
grep -r "product-market fit" episodes/

# Find videos discussing SEO strategies
grep -ri "SEO\|search engine" episodes/

# Find conversion optimization content
grep -ri "conversion\|CRO\|optimization" episodes/
```

### Programmatic Access
Parse the YAML frontmatter with your preferred language:

**Python example:**
```python
import yaml

with open('episodes/some-video/transcript.md', 'r') as f:
    content = f.read()

# Split frontmatter and content
parts = content.split('---', 2)
frontmatter = yaml.safe_load(parts[1])
transcript_text = parts[2]

print(f"Title: {frontmatter['title']}")
print(f"Channel: {frontmatter['channel']}")
print(f"Topics: {', '.join(frontmatter['topics'])}")
```

## Video Selection Criteria

Videos in this collection were selected based on:

1. **View count** - Popularity indicates proven value
2. **Educational content** - Actionable strategies, not just inspiration
3. **Expert credibility** - Content from recognized growth marketing leaders
4. **Practical application** - Tactics you can implement immediately
5. **Evergreen value** - Principles that remain relevant over time

## Topics Covered

This collection covers essential growth marketing topics including:

### Acquisition & Traffic
- SEO and organic search strategies
- Content marketing fundamentals
- Social media marketing
- Paid acquisition strategies

### Conversion & Optimization
- Landing page optimization
- Conversion rate optimization (CRO)
- Email marketing
- Marketing funnels

### Product & Strategy
- Product-market fit
- MVP development
- Growth loops and viral mechanics
- Startup growth strategies

### Channels & Distribution
- YouTube marketing
- Facebook/Instagram marketing
- LinkedIn B2B strategies
- Content distribution

## Featured Experts

### Y Combinator
- **Sam Altman** - OpenAI CEO, former YC President
- **Peter Thiel** - PayPal co-founder, Founders Fund
- **Michael Seibel** - YC Group Partner, Twitch co-founder
- **Kevin Hale** - YC Group Partner, Wufoo founder

### Neil Patel
- Co-founder of Neil Patel Digital
- NYT bestselling author
- Helped companies like Amazon, NBC, GM, HP grow

### HubSpot
- Pioneers of inbound marketing
- Marketing automation platform
- Educational content for marketers

### Lenny Rachitsky
- Former Airbnb product lead
- Growth advisor to top startups
- Creator of Lenny's Newsletter (1M+ subscribers)

## Use Cases

- **Learning** - Study proven growth strategies from the best
- **Research** - Search across hours of expert content in seconds
- **AI Training** - Use structured data for fine-tuning or RAG applications
- **Reference** - Quick access to specific tactics and frameworks
- **Team Training** - Share specific videos and transcripts with your team

## Contributing

Want to suggest additional videos? Open an issue with:
- Video URL
- Why it's valuable for growth marketers
- View count and channel information

## Updating Transcripts

To download transcripts for new videos:

```bash
cd scripts
./download-transcripts.sh
```

The script will:
- Check for new videos in the curated list
- Download transcripts for any videos not yet processed
- Skip videos that already have transcripts
- Organize everything into the proper folder structure

## Credits

- **Video Content**: All content belongs to the original creators
- **Channels**: Y Combinator, Neil Patel, HubSpot Marketing, Lenny's Podcast, Noah Kagan, and others
- **Transcripts**: Auto-generated via YouTube, extracted using yt-dlp

## Disclaimer

This archive is for educational and research purposes. All content belongs to the original creators. If you use these transcripts:
- Provide proper attribution to the original video and creator
- Link back to the original YouTube videos
- Support the creators by subscribing and engaging with their content

## License

Transcripts are provided as-is for educational purposes. All rights to the original content belong to their respective creators.

---

**Inspired by:** [Lenny's Podcast Transcripts](https://github.com/ChatPRD/lennys-podcast-transcripts)

**Related Collections:**
- [HR Heretics Transcripts](https://github.com/yourusername/hr-heretics-transcripts) - For People/HR professionals
