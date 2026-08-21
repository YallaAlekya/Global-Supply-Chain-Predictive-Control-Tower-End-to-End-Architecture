## 🎯 Business Problem & Solution
Global supply chains suffer from reactive risk management, leading to high demurrage fees, inventory stockouts, and undetected spoilage during transit. 

This solution acts as a **Predictive Control Tower** that:
- **Monitors IoT Telemetry:** Tracks real-time container temperature and route weather indexes.
- **Predicts Delays:** Uses a weighted risk-scoring model in PySpark to identify high-risk shipments before delays occur.
- **Optimizes Inventory:** Triggers dynamic reorder alerts when regional warehouse stock dips below safety thresholds.

# Global-Supply-Chain-Predictive-Control-Tower-End-to-End-Architecture
```mermaid
graph TD
    subgraph Storage ["☁️ Azure ADLS Gen2 Data Lake"]
        B["🟤 bronze-data (Raw Ingestion)"]
        S["⚪ silver-data (Enriched Data)"]
        G["🟡 gold-data (Star Schema Delta)"]
    end

    subgraph Compute ["⚡ Azure Databricks (PySpark)"]
        ETL["⚙️ PySpark Medallion Pipeline & Risk Engine"]
    end

    subgraph Fabric ["🏛️ Microsoft Fabric & OneLake"]
        Shortcut["🔗 OneLake Shortcut (Zero-Copy)"]
        Lakehouse["💎 Fabric Lakehouse (lh_supplychain)"]
        Model["⚡ Direct Lake Semantic Model"]
    end

    subgraph Presentation ["🎛️ Power BI Presentation"]
        Dashboard["📊 Dark-Mode Control Tower Dashboard"]
    end

    B --> ETL
    ETL --> S
    S --> ETL
    ETL --> G
    G -->|Zero-Copy Link| Shortcut
    Shortcut --> Lakehouse
    Lakehouse --> Model
    Model --> Dashboard 
```
> 💡 **Note:**
# The visuals below provide a summary preview of the dashboard and pipeline execution. For complete step-by-step instructions, raw PySpark notebooks, and DAX configurations, please refer to the **End-to-End Setup Guide (`GUIDE`)** in this repository.

![Power BI](https://img.shields.io/badge/Power_BI-%23F2C811.svg?style=for-the-badge&logo=powerbi&logoColor=black)
**#Power Bi Reports**
<img width="829" height="526" alt="image" src="https://github.com/user-attachments/assets/cfc45202-e979-4e69-baec-bd0a0e1b878d" />
<img width="822" height="528" alt="image" src="https://github.com/user-attachments/assets/a3b4cb9a-8e1c-4e26-970a-e6713b98f946" />
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-%20%23008272.svg?style=for-the-badge&logo=microsoft&logoColor=white) / ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
**#Notebook - Pyspark (Refer to steps docs)**
<img width="982" height="329" alt="image" src="https://github.com/user-attachments/assets/7daf8394-1b79-46fe-9be8-29dfe7527353" />
<img width="988" height="336" alt="image" src="https://github.com/user-attachments/assets/090cb50a-3b66-48e6-8967-0d252eb02392" />
![Databricks](https://img.shields.io/badge/Databricks-%23FF3621.svg?style=for-the-badge&logo=databricks&logoColor=white)
**#Bronze--Silver--Gold Databricks Code..  (Full code available in Steps Document)**
<img width="1071" height="515" alt="image" src="https://github.com/user-attachments/assets/e27a0e4d-c044-4f41-b05d-ceb6c251262d" />






