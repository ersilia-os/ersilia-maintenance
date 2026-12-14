# 🧪 Weekly Model Testing Report
---

**🗓️ Date:** 2026-12-14T10:10:10Z

This report summarizes the results of the **weekly shallow tests** run with the `ersilia` CLI on the selected repositories from `picked_weekly.json`.

Each model has been tested using:

```bash
ersilia fetch <repository_name> --from_github
ersilia test <repository_name> --shallow --from_github
```

### 📋 Status Legend
- ✅ **Passed:** All checks completed successfully.
- 🚨 **Failed:** One or more checks failed, or the test did not complete.

🔎 For detailed test outputs, see the file: `reports/weekly_test_summary.txt`.

---

### 📊 Test Results

| 🧬 repository_name | 🪪 slug | 🧭 test | ⏰ test_date |
|--------------------|---------|---------|--------------|
| eos8fth | redial-2020 | ✅ | 2026-12-14T10:14:45Z |
| eos8h6g | avalon | ✅ | 2026-12-14T10:17:32Z |
| eos8ioa | natural-product-score | ✅ | 2026-12-14T10:20:22Z |
| eos6o0z | grover-qm7 | ✅ | 2026-12-14T10:25:40Z |
| eos77w8 | grover-sider | ✅ | 2026-12-14T10:30:34Z |
| eos7ike | entry-rules | ✅ | 2026-12-14T10:34:27Z |
| eos7jlv | gdbmedchem-similarity | 🚨 | 2026-12-14T10:36:34Z |
| eos7kpb | h3d-virtual-screening-cascade | ✅ | 2026-12-14T10:40:52Z |
| eos7l5m | efflux-gram-negative | ✅ | 2026-12-14T10:50:30Z |
| eos7m30 | admet-ai-exact | 🚨 | 2026-12-14T10:56:12Z |
