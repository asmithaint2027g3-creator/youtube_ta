# TrustGrid.AI — Executive Video Showcase Platform

Official, production-grade video showcase platform for TrustGrid.AI featuring three completed cinematic technology films.

## Featured Films

1. **Beyond AI Models: How TrustGrid.AI Engineers Enterprise AI** (03:54)
   - *Category:* Company Introduction
   - *Description:* Why generative models alone cannot transform operations without sovereign data infrastructure, governance, and deterministic execution.
2. **Building the AI Factory: GPU Infrastructure, Data Centers and High-Performance Networking** (03:54)
   - *Category:* AI Infrastructure
   - *Description:* GPU cluster topologies, 100 kW+ liquid cooling physics, RoCEv2 optical fabrics, and turnkey DBOT delivery.
3. **From Manual Workflows to Autonomous Enterprises: The Power of Agentic AI** (03:55)
   - *Category:* Agentic Enterprise
   - *Description:* DAG multi-agent swarms, parallel invoice verification, evidentiary dossiers, and Human-in-the-Loop governance.

---

## Deploy to Vercel in 1-Click

1. Import this repository (`https://github.com/asmithaint2027g3-creator/youtube_ta.git`) into your [Vercel Dashboard](https://vercel.com/new).
2. Framework Preset: **Other** (Static HTML).
3. Root Directory: `./` (leave default).
4. Build Command: (leave empty).
5. Output Directory: (leave empty).
6. Click **Deploy**.

Vercel will immediately deploy the showcase with custom range requests, HTTP caching, and responsive playback across mobile, tablet, and desktop.

---

## Future YouTube Publication Integration

When the review process is complete and videos are published to YouTube, update `VIDEOS_DATA` inside `index.html`:

```javascript
{
  id: "video_01",
  title: "Beyond AI Models: How TrustGrid.AI Engineers Enterprise AI",
  status: "Published",             // Update status
  sourceType: "youtube",           // Switch from 'mp4' to 'youtube'
  youtubeId: "YOUR_YOUTUBE_ID",    // Paste YouTube ID
  ...
}
```

---

© 2026 TrustGrid.AI. Confidential Executive Review.
