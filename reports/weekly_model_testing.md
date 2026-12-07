# 🧪 Weekly Model Testing Report
---

**🗓️ Date:** 2026-12-07T10:08:17Z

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
| eos9bll | pkasso | ✅ | 2026-12-07T10:38:16Z |
| eos3wzy | qupkake | ✅ | 2026-12-07T10:49:07Z |
| eos7yti | osm-series4 | ✅ | 2026-12-07T10:58:32Z |
| eos80ch | malaria-mam | ✅ | 2026-12-07T11:01:56Z |
| eos82v1 | smi-ted | ✅ | 2026-12-07T11:07:57Z |
| eos8a4x | rdkit-descriptors | ✅ | 2026-12-07T11:10:54Z |
| eos8a5g | molbloom | ✅ | 2026-12-07T11:13:57Z |
| eos8aa5 | kgpgt-embedding | ✅ | 2026-12-07T11:22:13Z |
| eos8d8a | mycpermcheck | ✅ | 2026-12-07T11:31:15Z |
| eos8fma | stoned-sampler | ✅ | 2026-12-07T11:35:56Z |
