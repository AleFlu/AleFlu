# Hi, I'm Alessandro 👋

I'm doing my **MSc in Computer Science** at the **University of Cagliari**, in the *Applied Artificial Intelligence* track. I work on machine learning, NLP and data engineering: streaming pipelines, LLM agents, and tools I use myself.

- 🥈 **2nd place in 2 of the 3 tracks** at the CEI-Sphere Cloud-Edge-IoT Hackathon (Cagliari, 2026)
- 450-hour full-stack internship at Maxtrino (React, C#, VB.NET, SQL)
- Currently working on multi-agent reinforcement learning and retrieval-augmented generation

**ML / NLP and data engineering, open to internships and junior roles.**

## Projects

### Apps

<table>
  <tr>
    <td width="40%"><a href="https://github.com/AleFlu/Sottovoce"><img src="assets/sottovoce.gif" width="100%" alt="Sottovoce: from a video to Italian subtitles, edited and exported"></a></td>
    <td width="60%">
      <h3><a href="https://github.com/AleFlu/Sottovoce">Sottovoce</a></h3>
      <p>Desktop app that makes Italian subtitles for your videos, fully offline. It transcribes Italian speech, translates English, Spanish, French or German into Italian with a local LLM, recognises who is speaking, and exports SRT or an MP4 with burned-in captions for reels. One-line install on macOS and Windows.</p>
      <p><code>Python</code> <code>faster-whisper</code> <code>Gemma 4</code> <code>llama.cpp</code> <code>PySide6</code> <code>FFmpeg</code></p>
    </td>
  </tr>
</table>

### Data engineering

<table>
  <tr>
    <td width="40%"><a href="https://github.com/AleFlu/iot-streaming-pipeline"><img src="assets/iot-pipeline.gif" width="100%" alt="Grafana dashboard with live sensor metrics and fire detection"></a></td>
    <td width="60%">
      <h3><a href="https://github.com/AleFlu/iot-streaming-pipeline">IoT Streaming Pipeline</a></h3>
      <p>Real-time fire and anomaly detection on 4 sensor nodes, on a Lambda architecture with a streaming layer and a batch layer. Fully containerised.</p>
      <p><code>Kafka</code> <code>Spark Structured Streaming</code> <code>MongoDB</code> <code>Elasticsearch</code> <code>Grafana</code> <code>Docker</code></p>
    </td>
  </tr>
</table>

### LLM agents and RAG

<table>
  <tr>
    <td width="40%"><a href="https://github.com/AleFlu/civicflow-ai-cei-hackathon"><img src="assets/civicflow.png" width="100%" alt="CivicFlow AI web interface"></a></td>
    <td width="60%">
      <h3><a href="https://github.com/AleFlu/civicflow-ai-cei-hackathon">CivicFlow AI</a> 🥈</h3>
      <p>2nd place at the hackathon. An LLM agent that turns a city's green-mobility goals into an interoperability model (stakeholders, shared standards, capabilities) as JSON, using tool calling on real data and a guardrail that rejects invented standards.</p>
      <p><code>Java</code> <code>Jakarta EE</code> <code>Open Liberty</code> <code>LangChain4j</code> <code>Tool calling</code> <code>RAG</code></p>
    </td>
  </tr>
  <tr>
    <td width="40%"><a href="https://github.com/ChiccoSechi/unirag"><img src="https://raw.githubusercontent.com/ChiccoSechi/ChiccoSechi/main/assets/unirag.png" width="100%" alt="unirag RAG pipeline and Telegram bot"></a></td>
    <td width="60%">
      <h3><a href="https://github.com/ChiccoSechi/unirag">UniRAG</a></h3>
      <p>With <a href="https://github.com/ChiccoSechi">Francesco (@ChiccoSechi)</a>. A Telegram bot that answers questions about the UniCa CS Master's degree using only official sources, and cites each one.</p>
      <p><code>RAG</code> <code>bge-m3</code> <code>Gemma</code> <code>Cloudflare Workers AI</code> <code>Vectorize</code> <code>Telegram</code></p>
    </td>
  </tr>
</table>

### Mobile

<table>
  <tr>
    <td width="40%"><a href="https://github.com/AleFlu/EcoDrop"><img src="https://raw.githubusercontent.com/AleFlu/EcoDrop/HEAD/app/src/main/res/drawable/logo.png" width="100%" alt="EcoDrop logo"></a></td>
    <td width="60%">
      <h3><a href="https://github.com/AleFlu/EcoDrop">EcoDrop</a></h3>
      <p>Bachelor's project (2024), written by hand in Java before AI coding tools. An Android prototype for recycling: where each item goes, a colour-coded collection calendar, bulky-waste pickup booking, reports and a personal area, with validation on every form.</p>
      <p><code>Java</code> <code>Android SDK</code> <code>RecyclerView</code> <code>Material Components</code></p>
    </td>
  </tr>
</table>

### Collaborations

<table>
  <tr>
    <td width="40%"><a href="https://thisisnotred.pages.dev/"><img src="https://raw.githubusercontent.com/ChiccoSechi/ChiccoSechi/main/assets/thisisnotred.png" width="100%" alt="This is not red! home page"></a></td>
    <td width="60%">
      <h3><a href="https://github.com/Bacchiu/ThisIsNotRed">This is not red!</a></h3>
      <p>Project by <a href="https://github.com/Bacchiu">Federico (@Bacchiu)</a>, which I contributed to. A colour vision test you take at home that estimates the type and strength of colour blindness, plus a simulator that shows others how you see colours. 6 languages, works offline, no third-party resources.</p>
      <p><a href="https://thisisnotred.pages.dev/">Live site</a></p>
      <p><code>JavaScript</code> <code>HTML/CSS</code> <code>Python</code> <code>Accessibility</code></p>
    </td>
  </tr>
</table>

### Others
- [FlexGrid](https://github.com/Bacchiu/flexGrid-cei-hackathon) 🥈: 2nd place at the hackathon, with [Federico (@Bacchiu)](https://github.com/Bacchiu). A virtual power plant aggregator that adjusts a company's PV, EV chargers and HVAC in response to grid signals, orchestrated from edge to cloud (FastAPI, MQTT, InfluxDB, Grafana, Kubernetes/Helm, OpenSlice).
- [SmartFarm](https://github.com/ChiccoSechi/SmartFarm): real-time IoT pipeline for a smart farm, with anomaly alerts computed inside the database (MQTT, Telegraf, InfluxDB, MongoDB, Grafana, Docker).

## Tech

**Languages:** Python · Java · TypeScript/JavaScript · SQL · C# · OCaml<br>
**ML & AI:** scikit-learn · XGBoost · PettingZoo (MARL) · RAG · LLM agents · Whisper · llama.cpp<br>
**Data:** Kafka · Spark · MongoDB · Elasticsearch · InfluxDB · PostgreSQL<br>
**Infra & tools:** Docker · Kubernetes/Helm · Cloudflare · GitHub Actions · Grafana · Git

## Contact

[LinkedIn](https://www.linkedin.com/in/alessandro-piras-74503a275/) · w.alessandro.piras@gmail.com
