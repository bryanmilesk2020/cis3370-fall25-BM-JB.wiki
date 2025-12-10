# 🔍 Encrypted Traffic Malware Detection Using Zeek + Machine Learning

This project analyzes encrypted network traffic (TLS/SSL) to determine whether a session is malicious or benign without decrypting it.
It uses:

**Zeek** to extract connection and TLS metadata

**Feature engineering** to convert Zeek logs into **ML-ready data**

**Machine Learning **(_Random Forest_ / Gradient Boosting) to classify malicious encrypted sessions

**Elasticsearch + Kibana** to visualize and monitor suspicious TLS flows in near-real-time

This methodology is used in real-world SOCs, threat detection engineering, and network security analysis.