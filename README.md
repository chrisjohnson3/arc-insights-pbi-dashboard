# Arc Insights Power BI Dashboard

A Power BI template (.pbit) that provides Arc-enabled server and SQL Server inventory, ESU forecasting, and Azure modernization cost estimates across your Azure subscriptions.

## Credits

This dashboard is based on the [Arc Insights PBI Dashboard](https://github.com/Azure/arc_jumpstart_drops/tree/main/ui_dashboard_workbook/arc_pbi_dashboard) originally created by [Mark Jones](https://github.com/markjones-msft) (Microsoft), hosted as part of the [Azure Arc Jumpstart Drops](https://jumpstart.azure.com/azure_jumpstart_drops) community.

This version modifies the original by replacing the `AzureResourceGraph` custom connector with an Azure Logic App proxy, enabling **scheduled refresh in Power BI Service without an on-premises data gateway**.

---

## Prerequisites

- Power BI Desktop
- Power BI Pro license or Fabric capacity (for publishing and scheduled refresh)
- Azure subscription with Arc-enabled servers
- Contributor access to deploy a Logic App and assign RBAC roles

---

## Step 1 — Deploy the Logic App

1. In the Azure Portal, create a **Logic App (Consumption)**
2. Add a **When an HTTP request is received** trigger with this schema:
```json
    {
        "type": "object",
        "properties": {
            "query": {
                "type": "string"
            }
        }
    }
```
3. Add an **HTTP** action:
    - Method: `POST`
    - URI: `https://management.azure.com/providers/Microsoft.ResourceGraph/resources?api-version=2021-03-01`
    - Headers: `Content-Type: application/json`
    - Body: `@triggerBody()`
    - Authentication: **Managed Identity**, Audience: `https://management.azure.com`
4. Add a **Response** action:
    - Status code: `200`
    - Body: `@body('HTTP')`
    - Headers: `Content-Type: application/json`
5. Save the Logic App and copy the **HTTP trigger URL**

---

## Step 2 — Enable Managed Identity and Assign RBAC

1. Go to the Logic App → **Settings → Identity → System assigned → On → Save**
2. For each subscription you want to query, assign the **Reader** role to the Logic App's managed identity:
   - Subscription → **Access control (IAM) → Add role assignment → Reader → Managed Identity → select your Logic App**

---

## Step 3 — Open the .pbit

1. Download `arc_insights_dashboard_jumpstart_V2.pbit` from this repo
2. Open in **Power BI Desktop**
3. When prompted, enter your parameters:
   - **LogicAppBaseUrl**: The base URL of your Logic App trigger (without query string parameters)
     - Example: `https://prod-xx.westus2.logic.azure.com:443/workflows/xxxxxx/triggers/When_an_HTTP_request_is_received/paths/invoke`
   - **LogicAppSig**: The `sig` value from your Logic App trigger URL
     - Example: `xxxxxxxxxxxxxxxxxxxxxxxxxx`

> **Tip:** Your full Logic App trigger URL looks like:
> `https://prod-xx.westus2.logic.azure.com:443/workflows/.../invoke?api-version=2016-10-01&sp=...&sv=1.0&sig=YOUR_SIG_HERE`
> The `LogicAppBaseUrl` is everything before the `?` and `LogicAppSig` is the value after `sig=`

---

## Step 4 — Publish to Power BI Service

1. In Power BI Desktop, **File → Publish → Publish to Power BI**
2. Select your workspace
3. In Power BI Service, go to the semantic model → **Settings → Gateway and cloud connections**
4. For each data source, open the connection settings and configure:
   - Authentication method: **Anonymous**
   - Privacy level: **Organizational**
   - Check **Skip test connection**
5. Trigger a manual refresh to confirm everything is working

---

## Step 5 — Set Up Scheduled Refresh

1. Semantic model → **Settings → Refresh**
2. Toggle on **Configure a refresh schedule**
3. Set your desired frequency and times
4. Hit **Apply**

---

## Report Pages

- **Servers** — Arc-enabled server inventory and status
- **SQL Instances** — SQL Server inventory, versions, and licensing
- **SQL VM Databases** — Azure SQL VM database inventory
- **Extensions** — Arc extension deployment status
- **ESU Forecast** — Extended Security Update cost forecasting with savings options

---

## Notes

- The `dim_sql_patches` query has been disabled in this version. SQL patch level data from `learn.microsoft.com` requires a browser-based connector not supported in Power BI Service scheduled refresh.
- All dimension CSVs are sourced from the [Arc Jumpstart Drops repository](https://github.com/Azure/arc_jumpstart_drops/tree/main/ui_dashboard_workbook/arc_pbi_dashboard/artifacts/reference).
- ESU pricing figures are estimates based on current Microsoft licensing rules. Always refer to official Microsoft documentation for accurate pricing.
