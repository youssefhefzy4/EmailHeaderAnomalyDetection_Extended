# Raw Email Data

Place downloaded email corpora here **before** running `make_dataset.py`.

## Dataset A — SpamAssassin Public Corpus

Expected layout:
```
data/raw/spamassassin/
    ham/          # easy_ham + hard_ham
    spam/         # spam + spam_2
```

Download with:
```bash
bash scripts/download_datasets.sh
```

Or manually from: https://spamassassin.apache.org/old/publiccorpus/

## Dataset B — Phishing Corpus

Expected layout:
```
data/raw/phishing/
    ham/          # legitimate emails
    phishing/     # phishing emails
```

Sources:
- Nazario Phishing Corpus: https://github.com/nickcowner/nazario-phishing
- Jose Marcio's Phishing:  https://monkey.org/~jose/phishing/
- PhishTank:               https://www.phishtank.com/developer_info.php
