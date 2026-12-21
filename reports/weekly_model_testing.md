# 🧪 Weekly Model Testing Report
---

**🗓️ Date:** 2026-12-21T10:08:53Z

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
| eos7ye0 | chemfh | ✅ | 2026-12-21T10:15:04Z |
| eos81ew | ncats-pampa5 | ✅ | 2026-12-21T10:18:54Z |
| eos8451 | grover-esol | ✅ | 2026-12-21T10:24:24Z |
| eos85a3 | grover-lipo | ✅ | 2026-12-21T10:29:46Z |
| eos2e3s | antimicrobial-activity-paeruginosa | 🚨 | 2026-12-21T10:36:43Z |
| eos5guo | erg-fingerprints | ✅ | 2026-12-21T10:39:42Z |
| eos5jz9 | ncats-cyp2c9 | ✅ | 2026-12-21T10:44:34Z |
| eos6m2k | mole-antimicrobial | ✅ | 2026-12-21T10:50:02Z |
| eos6tpo | chebifier | ✅ | 2026-12-21T11:05:08Z |
| eos7a45 | coprinet-molecule-price | ✅ | 2026-12-21T11:09:33Z |
