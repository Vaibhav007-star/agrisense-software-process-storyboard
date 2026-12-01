# CIA I Presentation Script (3–5 Minutes) — AgriSense Storyboard

**Target Timing:** ~4 minutes (leaves 1 minute for Q&A)

---

### Page 1: Product Vision (~30 sec)
> "Good morning/afternoon. My storyboard is on **AgriSense**, a **Smart Crop and Mandi Advisory App** designed to take an agriculture software idea from concept to working software. Smallholder farmers often struggle with unpredictable weather and opaque local *Mandi* prices. AgriSense solves this with an **offline-first, regional-language mobile app** that works even on 2G networks."

### Page 2: Nature of Software, Domains & Legacy Systems (~35 sec)
> "Looking at the **Nature of Software**, AgriSense is intangible and doesn't wear out physically—but it *deteriorates* if we don't update seasonal crop rules and Mandi APIs. It spans **Mobile/Web**, **Data Analytics**, and is **IoT-ready** for future soil sensors. For **Legacy Software**, we don't replace existing government Mandi portals (*Agmarknet/APMC*) or weather feeds; instead, we wrap them with a **Legacy Adapter Layer** that normalizes CSV/XML data into clean JSON."

### Page 3: Prescriptive Process Model — Incremental Model (~40 sec)
> "I chose the **Incremental Process Model** over Waterfall, Prototyping, or Spiral. Why? Farmers need core crop and weather alerts *before* the sowing season starts—Waterfall would make them wait until the very end. With Incremental:
> - **Increment 1** delivers offline crop & weather alerts.
> - **Increment 2** adds live Mandi prices via the Legacy Adapter.
> - **Increment 3** adds pest photo guidance and regional voice support based on real farmer feedback."

### Page 4: Communication & Planning (~40 sec)
> "Moving into the **Generic Process Framework**:
> - In **Communication**, we interview farmers and agronomists to capture offline and local-language needs—guided by Hooker's **Reason It Exists** and **KISS** principles. Here, a **Customer Myth** (*'a general objective is enough to start coding'*) could derail us by missing quintal/kg conversions and 2G constraints.
> - In **Planning**, we align increments with the crop calendar and build a risk register. A **Management Myth** (*'we can add more programmers if we're late'*) would actually slow us down due to Brooks's Law."

### Page 5: Modeling (~30 sec)
> "In **Modeling**, we design a clean 3-layer architecture—an icon/voice UI backed by an offline SQLite cache, core rule/normalizer services, and external feeds. We apply **Plan Ahead for Reuse** and **Open to the Future**, while avoiding the myth that generic standard books alone are enough without tailoring for rural UX."

### Page 6: Construction (~30 sec)
> "In **Construction**, we write modular code and run 4 levels of testing: Unit tests for fertilizer/price math, Integration tests for the Legacy Mandi Adapter, 2G/offline stress tests, and farmer usability tests. We counter the **Practitioner Myth** (*'once it works, our job is done'*) because 60–80% of effort is ongoing seasonal maintenance."

### Page 7: Deployment (~25 sec)
> "In **Deployment**, we roll out via a 50-farmer district pilot, then Play Store/APK distribution, with a feedback loop feeding Increments 2 and 3. We avoid the myth that quality can only be checked after deployment—because **Technical Reviews** and **SQA** verified quality earlier."

### Page 8: Umbrella Activities & Conclusion (~25 sec)
> "Finally, **8 Umbrella Activities**—like Risk Management, SQA, Technical Reviews, SCM, and Measurement—run continuously across all 5 stages. Together with the **Incremental Model**, they ensure AgriSense moves reliably from an idea to working software. Thank you—I'm happy to take any questions."

---

## Likely Faculty Q&A Cheat Sheet

1. **Why did you choose the Incremental Model instead of Waterfall or Spiral?**
   - *Answer:* Waterfall is too rigid and delays farmer feedback until the end, risking rejection on 2G/usability issues. Spiral is ideal for huge high-risk defense/aerospace budgets, whereas Incremental gives us fast seasonal releases (Crop/Weather first, Mandi second) while we still handle risks via Umbrella Activities.
2. **How do Umbrella Activities differ from Generic Framework Activities?**
   - *Answer:* Framework activities (*Communication, Planning, Modeling, Construction, Deployment*) happen sequentially/iteratively to build the software. Umbrella activities (*Risk Management, SQA, SCM, Tracking, Reviews, etc.*) run **continuously across all stages** to control quality, risk, and change.
3. **Where does Legacy Software appear in your app?**
   - *Answer:* Existing government Mandi portals (Agmarknet/APMC), weather department feeds, and FPO Excel/paper records. Instead of rewriting them, we build an Adapter Layer to clean and compress their data for 2G mobile sync.
4. **Give one example of a Software Myth and how you prevented it.**
   - *Answer:* The Practitioner Myth (*"Once we write the program and it works, our job is done"*). In AgriSense, crop advisories change by season and Mandi APIs change format, so we planned ongoing maintenance and modular adapters from the start.
