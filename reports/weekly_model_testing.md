# 🧪 Weekly Model Testing Report
---

**🗓️ Date:** 2026-12-28T10:08:24Z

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
| eos238c | mesh-therapeutic-use | ✅ | 2026-12-28T10:17:26Z |
| eos2a9n | chembl-similarity | ✅ | 2026-12-28T10:25:02Z |
| eos2ta5 | cardiotoxnet-herg | ✅ | 2026-12-28T10:29:02Z |
| eos3wac | moldeberta-smiles-encoder | ✅ | 2026-12-28T10:33:18Z |
| eos5jv3 | mycopermenet | ✅ | 2026-12-28T10:37:02Z |
| eos69jj | neisseria-gonorrhoeae-activity | ✅ | 2026-12-28T10:42:19Z |
| eos8lok | s2dv-hbv | ✅ | 2026-12-28T10:45:01Z |
| eos93h2 | image-mol-gpcr | ✅ | 2026-12-28T10:47:54Z |
| eos9f7c | paeruginosa-permeation | ✅ | 2026-12-28T10:55:11Z |
| eos2hbd | passive-permeability | ✅ | 2026-12-28T11:00:49Z |
