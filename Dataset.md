**### Dataset Overview**
The **UNB CIC-IDS-2018** (Canadian Institute for Cybersecurity Intrusion Detection System) dataset is a large-scale, modern collection of network traffic designed for evaluating intrusion detection systems, particularly those based on machine learning.

**Data Source and Acquisition: **

Official Source: [University of New Brunswick CIC IDS 2018 Official Page](https://www.unb.ca/cic/datasets/ids-2018.html)

Download Location: Downloaded from AWS S3 Public Dataset.
Acquisition Method: Use the AWS CLI (Command Line Interface) to sync the S3 bucket to your local machine. You typically do not need an AWS account.

Raw Data Volume	Includes large volumes of PCAP (Packet Capture) files. The full dataset is over 450 GB (Raw PCAPs) and 16 million records (Extracted Features).

**Data Structure & Content**

The dataset is generally provided in two formats:

Raw Data: Large volumes of PCAP files containing the complete network traffic. These are essential for deep forensic analysis (e.g., using Wireshark).

Extracted Features: CSV files where features (flow duration, packet counts, protocols, etc.) have been extracted from the PCAPs using the CICFlowMeter tool. This is often used for training machine learning models.

Activity Type: Contains mixed normal and malicious activity (Benign/Attack).

Attack Scenarios: Includes seven different attack types to simulate a diverse threat landscape:

Denial of Service (DoS/DDoS), Brute-force Attacks, Web Attacks, Botnet, Heartbleed, Infiltration, & Malware Command and Control (C2)

**Step 1: Install the AWS CLI**

# Update package list
sudo apt update

# Install the AWS CLI (using curl/unzip method or apt, the latter is often simpler)
# This is a common method for Debian-based systems like Kali:
sudo apt install -y awscli

# Verify installation
aws --version

**Step 2: Create a Local Directory**

# Create the directory
mkdir -p ~/CIC-IDS-2018/raw_pcaps

# Navigate into the directory
cd ~/CIC-IDS-2018/raw_pcaps

Yes, since the dataset is hosted on Amazon S3, you will need to use the AWS Command Line Interface (CLI) to download the PCAP files, especially because they are large and numerous.

Here are the commands you should include on your wiki page:

💾 Data Acquisition Commands (Kali VM)
Step 1: Install the AWS CLI
First, ensure the AWS CLI is installed on your Kali VM.

Bash

# Update package list
sudo apt update

# Install the AWS CLI (using curl/unzip method or apt, the latter is often simpler)
# This is a common method for Debian-based systems like Kali:
sudo apt install -y awscli

# Verify installation
aws --version
Step 2: Create a Local Directory
Create a dedicated folder in your VM to store the large PCAP files.

Bash

# Create the directory
mkdir -p ~/Forensics_Data/CIC-IDS-2018/raw_pcaps

# Navigate into the directory
cd ~/Forensics_Data/CIC-IDS-2018/raw_pcaps

**Step 3: Download the PCAP Files using aws s3 sync**

# *WARNING: This command downloads a very large amount of data (200+ GB)
# and can take many hours depending on your internet connection.*

# Use 'sync' to copy all files recursively from the S3 path to the current local directory (.)
aws s3 sync --no-sign-request s3://cse-cic-ids2018/Original\ Network\ Traffic\ and\ Log\ data/ .