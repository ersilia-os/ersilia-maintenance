# 🧪 Weekly Model Testing Report
---

**🗓️ Date:** 2026-11-30T10:08:51Z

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
| eos4qda | fasmifra | ✅ | 2026-11-30T10:15:36Z |
| eos6ru3 | whales-qmug | ✅ | 2026-11-30T10:18:53Z |
| eos4avb | image-mol-embeddings | ✅ | 2026-11-30T10:21:19Z |
| eos7dg4 | ntd-rule | ✅ | 2026-11-30T10:23:39Z |
| eos7jio | rdkit-fingerprint | ✅ | 2026-11-30T10:26:04Z |
| eos7nno | ncats-cyp2d6 | ✅ | 2026-11-30T10:30:06Z |
| eos85mn | farm-representation | ✅ | 2026-11-30T10:33:45Z |
| eos7pw8 | syba-synthetic-accessibility | ✅ | 2026-11-30T10:37:26Z |
| eos7qga | datamol-smiles2canonical | ✅ | 2026-11-30T10:39:50Z |
| eos7w6n | grover-embedding | ✅ | 2026-11-30T10:43:19Z |
