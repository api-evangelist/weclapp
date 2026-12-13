# weclapp

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

weclapp is a German cloud ERP / CRM / commerce platform for small and mid-sized businesses, combining CRM, sales, order management, accounting, inventory / warehouse management, purchasing, and e-commerce in one SaaS suite. Every weclapp tenant exposes a documented REST API at https://<tenant>.weclapp.com/webapp/api/v1/ with a live Swagger, covering 150+ business entities - parties (customers, suppliers, contacts, leads), articles, sales orders, quotations, sales invoices, shipments, purchase orders, warehouses, and more. Authentication is a per-user API token sent in the AuthenticationToken request header.

**Areas:** ERP · CRM · Cloud ERP · Accounting · Inventory · Commerce · Germany · Order Management · Business Software · Software-as-a-Service

## weclapp on APIs.io

Everything profiled for weclapp is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/weclapp/](https://apis.io/providers/weclapp/)** — or go straight to one of the APIs or properties below.

### APIs (166)

- [weclapp Article API](https://apis.io/apis/weclapp/weclapp-article-api/) — Articles / products in the catalog.
- [weclapp Customer API](https://apis.io/apis/weclapp/weclapp-customer-api/) — Customer master data (a party in the customer role).
- [weclapp Purchase Order API](https://apis.io/apis/weclapp/weclapp-purchase-order-api/) — Purchase orders to suppliers.
- [weclapp Quotation API](https://apis.io/apis/weclapp/weclapp-quotation-api/) — Sales quotations / quotes.
- [weclapp Sales Invoice API](https://apis.io/apis/weclapp/weclapp-sales-invoice-api/) — Sales invoices.
- [weclapp Sales Order API](https://apis.io/apis/weclapp/weclapp-sales-order-api/) — Sales orders.
- [weclapp Shipment API](https://apis.io/apis/weclapp/weclapp-shipment-api/) — Outbound shipments / deliveries.
- [weclapp Absence Type API](https://apis.io/apis/weclapp/weclapp-absencetype-api/) — The absenceType API from weclapp, for absencetype.
- [weclapp Accounting Transaction API](https://apis.io/apis/weclapp/weclapp-accountingtransaction-api/) — The accountingTransaction API from weclapp, for accountingtransaction.
- [weclapp Approval API](https://apis.io/apis/weclapp/weclapp-approval-api/) — The approval API from weclapp, for approval.
- [weclapp Approval Group API](https://apis.io/apis/weclapp/weclapp-approvalgroup-api/) — The approvalGroup API from weclapp, for approvalgroup.
- [weclapp Approval Rule API](https://apis.io/apis/weclapp/weclapp-approvalrule-api/) — The approvalRule API from weclapp, for approvalrule.
- [weclapp Archived Email API](https://apis.io/apis/weclapp/weclapp-archivedemail-api/) — The archivedEmail API from weclapp, for archivedemail.
- [weclapp Article Accounting Code API](https://apis.io/apis/weclapp/weclapp-articleaccountingcode-api/) — The articleAccountingCode API from weclapp, for articleaccountingcode.
- [weclapp Article Category API](https://apis.io/apis/weclapp/weclapp-articlecategory-api/) — The articleCategory API from weclapp, for articlecategory.
- [weclapp Article Category Classification API](https://apis.io/apis/weclapp/weclapp-articlecategoryclassification-api/) — The articleCategoryClassification API from weclapp, for articlecategoryclassification.
- [weclapp Article Item Group API](https://apis.io/apis/weclapp/weclapp-articleitemgroup-api/) — The articleItemGroup API from weclapp, for articleitemgroup.
- [weclapp Article Price API](https://apis.io/apis/weclapp/weclapp-articleprice-api/) — The articlePrice API from weclapp, for articleprice.
- [weclapp Article Rating API](https://apis.io/apis/weclapp/weclapp-articlerating-api/) — The articleRating API from weclapp, for articlerating.
- [weclapp Article Status API](https://apis.io/apis/weclapp/weclapp-articlestatus-api/) — The articleStatus API from weclapp, for articlestatus.
- [weclapp Article Supply Source API](https://apis.io/apis/weclapp/weclapp-articlesupplysource-api/) — The articleSupplySource API from weclapp, for articlesupplysource.
- [weclapp Attendance API](https://apis.io/apis/weclapp/weclapp-attendance-api/) — The attendance API from weclapp, for attendance.
- [weclapp Bank Account API](https://apis.io/apis/weclapp/weclapp-bankaccount-api/) — The bankAccount API from weclapp, for bankaccount.
- [weclapp Bank Transaction API](https://apis.io/apis/weclapp/weclapp-banktransaction-api/) — The bankTransaction API from weclapp, for banktransaction.
- [weclapp Batch Number API](https://apis.io/apis/weclapp/weclapp-batchnumber-api/) — The batchNumber API from weclapp, for batchnumber.
- [weclapp Blanket Purchase Order API](https://apis.io/apis/weclapp/weclapp-blanketpurchaseorder-api/) — The blanketPurchaseOrder API from weclapp, for blanketpurchaseorder.
- [weclapp Blanket Sales Order API](https://apis.io/apis/weclapp/weclapp-blanketsalesorder-api/) — The blanketSalesOrder API from weclapp, for blanketsalesorder.
- [weclapp Business Holidays API](https://apis.io/apis/weclapp/weclapp-businessholidays-api/) — The businessHolidays API from weclapp, for businessholidays.
- [weclapp Calendar API](https://apis.io/apis/weclapp/weclapp-calendar-api/) — The calendar API from weclapp, for calendar.
- [weclapp Calendar Event API](https://apis.io/apis/weclapp/weclapp-calendarevent-api/) — The calendarEvent API from weclapp, for calendarevent.
- [weclapp Campaign API](https://apis.io/apis/weclapp/weclapp-campaign-api/) — The campaign API from weclapp, for campaign.
- [weclapp Campaign Participant API](https://apis.io/apis/weclapp/weclapp-campaignparticipant-api/) — The campaignParticipant API from weclapp, for campaignparticipant.
- [weclapp Cash Account API](https://apis.io/apis/weclapp/weclapp-cashaccount-api/) — The cashAccount API from weclapp, for cashaccount.
- [weclapp Cash Account Sheet API](https://apis.io/apis/weclapp/weclapp-cashaccountsheet-api/) — The cashAccountSheet API from weclapp, for cashaccountsheet.
- [weclapp Cash Account Transaction API](https://apis.io/apis/weclapp/weclapp-cashaccounttransaction-api/) — The cashAccountTransaction API from weclapp, for cashaccounttransaction.
- [weclapp Comment API](https://apis.io/apis/weclapp/weclapp-comment-api/) — The comment API from weclapp, for comment.
- [weclapp Commercial Language API](https://apis.io/apis/weclapp/weclapp-commerciallanguage-api/) — The commercialLanguage API from weclapp, for commerciallanguage.
- [weclapp Company Size API](https://apis.io/apis/weclapp/weclapp-companysize-api/) — The companySize API from weclapp, for companysize.
- [weclapp Contract API](https://apis.io/apis/weclapp/weclapp-contract-api/) — The contract API from weclapp, for contract.
- [weclapp Contract Authorization Unit API](https://apis.io/apis/weclapp/weclapp-contractauthorizationunit-api/) — The contractAuthorizationUnit API from weclapp, for contractauthorizationunit.
- [weclapp Contract Billing Group API](https://apis.io/apis/weclapp/weclapp-contractbillinggroup-api/) — The contractBillingGroup API from weclapp, for contractbillinggroup.
- [weclapp Contract Termination Reason API](https://apis.io/apis/weclapp/weclapp-contractterminationreason-api/) — The contractTerminationReason API from weclapp, for contractterminationreason.
- [weclapp Contract Type API](https://apis.io/apis/weclapp/weclapp-contracttype-api/) — The contractType API from weclapp, for contracttype.
- [weclapp Cost Center API](https://apis.io/apis/weclapp/weclapp-costcenter-api/) — The costCenter API from weclapp, for costcenter.
- [weclapp Cost Center Group API](https://apis.io/apis/weclapp/weclapp-costcentergroup-api/) — The costCenterGroup API from weclapp, for costcentergroup.
- [weclapp Cost Type API](https://apis.io/apis/weclapp/weclapp-costtype-api/) — The costType API from weclapp, for costtype.
- [weclapp CRM Call Category API](https://apis.io/apis/weclapp/weclapp-crmcallcategory-api/) — The crmCallCategory API from weclapp, for crmcallcategory.
- [weclapp CRM Event API](https://apis.io/apis/weclapp/weclapp-crmevent-api/) — The crmEvent API from weclapp, for crmevent.
- [weclapp CRM Event Category API](https://apis.io/apis/weclapp/weclapp-crmeventcategory-api/) — The crmEventCategory API from weclapp, for crmeventcategory.
- [weclapp Currency API](https://apis.io/apis/weclapp/weclapp-currency-api/) — The currency API from weclapp, for currency.
- [weclapp Custom Attribute Definition API](https://apis.io/apis/weclapp/weclapp-customattributedefinition-api/) — # Endpoint managing custom attribute definitions ## Note about the `entities` and `legacyEntities` properties The `legacyEntities` property lists types of…
- [weclapp Customer Category API](https://apis.io/apis/weclapp/weclapp-customercategory-api/) — The customerCategory API from weclapp, for customercategory.
- [weclapp Customer Lead Loss Reason API](https://apis.io/apis/weclapp/weclapp-customerleadlossreason-api/) — The customerLeadLossReason API from weclapp, for customerleadlossreason.
- [weclapp Customer Topic API](https://apis.io/apis/weclapp/weclapp-customertopic-api/) — The customerTopic API from weclapp, for customertopic.
- [weclapp Customs Tariff Number API](https://apis.io/apis/weclapp/weclapp-customstariffnumber-api/) — The customsTariffNumber API from weclapp, for customstariffnumber.
- [weclapp Document API](https://apis.io/apis/weclapp/weclapp-document-api/) — The document API from weclapp, for document.
- [weclapp Employee API](https://apis.io/apis/weclapp/weclapp-employee-api/) — The employee API from weclapp, for employee.
- [weclapp External Connection API](https://apis.io/apis/weclapp/weclapp-externalconnection-api/) — The externalConnection API from weclapp, for externalconnection.
- [weclapp Financial Year API](https://apis.io/apis/weclapp/weclapp-financialyear-api/) — The financialYear API from weclapp, for financialyear.
- [weclapp Fulfillment Provider API](https://apis.io/apis/weclapp/weclapp-fulfillmentprovider-api/) — The fulfillmentProvider API from weclapp, for fulfillmentprovider.
- [weclapp Helpdesk Customer Portal API](https://apis.io/apis/weclapp/weclapp-helpdeskcustomerportal-api/) — The helpdeskCustomerPortal API from weclapp, for helpdeskcustomerportal.
- [weclapp Incoming Goods API](https://apis.io/apis/weclapp/weclapp-incominggoods-api/) — The incomingGoods API from weclapp, for incominggoods.
- [weclapp Internal Transport Reference API](https://apis.io/apis/weclapp/weclapp-internaltransportreference-api/) — The internalTransportReference API from weclapp, for internaltransportreference.
- [weclapp Inventory API](https://apis.io/apis/weclapp/weclapp-inventory-api/) — # Endpoint managing inventories ## Creating an inventory You can create an inventory directly via `POST` on this endpoint, but there is also the additional…
- [weclapp Inventory Group API](https://apis.io/apis/weclapp/weclapp-inventorygroup-api/) — The inventoryGroup API from weclapp, for inventorygroup.
- [weclapp Inventory Item API](https://apis.io/apis/weclapp/weclapp-inventoryitem-api/) — The inventoryItem API from weclapp, for inventoryitem.
- [weclapp Inventory Transport Reference API](https://apis.io/apis/weclapp/weclapp-inventorytransportreference-api/) — The inventoryTransportReference API from weclapp, for inventorytransportreference.
- [weclapp Job API](https://apis.io/apis/weclapp/weclapp-job-api/) — The job API from weclapp, for job.
- [weclapp Lead Rating API](https://apis.io/apis/weclapp/weclapp-leadrating-api/) — The leadRating API from weclapp, for leadrating.
- [weclapp Lead Source API](https://apis.io/apis/weclapp/weclapp-leadsource-api/) — The leadSource API from weclapp, for leadsource.
- [weclapp Ledger Account API](https://apis.io/apis/weclapp/weclapp-ledgeraccount-api/) — The ledgerAccount API from weclapp, for ledgeraccount.
- [weclapp Legal Form API](https://apis.io/apis/weclapp/weclapp-legalform-api/) — The legalForm API from weclapp, for legalform.
- [weclapp Loading Equipment Identifier API](https://apis.io/apis/weclapp/weclapp-loadingequipmentidentifier-api/) — The loadingEquipmentIdentifier API from weclapp, for loadingequipmentidentifier.
- [weclapp Mail Template API](https://apis.io/apis/weclapp/weclapp-mailtemplate-api/) — The mailTemplate API from weclapp, for mailtemplate.
- [weclapp Manufacturer API](https://apis.io/apis/weclapp/weclapp-manufacturer-api/) — The manufacturer API from weclapp, for manufacturer.
- [weclapp Meta API](https://apis.io/apis/weclapp/weclapp-meta-api/) — The meta API from weclapp, for meta.
- [weclapp Notification API](https://apis.io/apis/weclapp/weclapp-notification-api/) — The notification API from weclapp, for notification.
- [weclapp Number Range API](https://apis.io/apis/weclapp/weclapp-numberrange-api/) — The numberRange API from weclapp, for numberrange.
- [weclapp Number Range Value API](https://apis.io/apis/weclapp/weclapp-numberrangevalue-api/) — The numberRangeValue API from weclapp, for numberrangevalue.
- [weclapp Opportunity API](https://apis.io/apis/weclapp/weclapp-opportunity-api/) — The opportunity API from weclapp, for opportunity.
- [weclapp Opportunity Topic API](https://apis.io/apis/weclapp/weclapp-opportunitytopic-api/) — The opportunityTopic API from weclapp, for opportunitytopic.
- [weclapp Opportunity Win Loss Reason API](https://apis.io/apis/weclapp/weclapp-opportunitywinlossreason-api/) — The opportunityWinLossReason API from weclapp, for opportunitywinlossreason.
- [weclapp Party API](https://apis.io/apis/weclapp/weclapp-party-api/) — The party API from weclapp, for party.
- [weclapp Party Rating API](https://apis.io/apis/weclapp/weclapp-partyrating-api/) — The partyRating API from weclapp, for partyrating.
- [weclapp Payment Run API](https://apis.io/apis/weclapp/weclapp-paymentrun-api/) — The paymentRun API from weclapp, for paymentrun.
- [weclapp Payment Run Item API](https://apis.io/apis/weclapp/weclapp-paymentrunitem-api/) — The paymentRunItem API from weclapp, for paymentrunitem.
- [weclapp Performance Record API](https://apis.io/apis/weclapp/weclapp-performancerecord-api/) — The performanceRecord API from weclapp, for performancerecord.
- [weclapp Personal Accounting Code API](https://apis.io/apis/weclapp/weclapp-personalaccountingcode-api/) — The personalAccountingCode API from weclapp, for personalaccountingcode.
- [weclapp Person Department API](https://apis.io/apis/weclapp/weclapp-persondepartment-api/) — The personDepartment API from weclapp, for persondepartment.
- [weclapp Person Role API](https://apis.io/apis/weclapp/weclapp-personrole-api/) — The personRole API from weclapp, for personrole.
- [weclapp Pick API](https://apis.io/apis/weclapp/weclapp-pick-api/) — The pick API from weclapp, for pick.
- [weclapp Pick Check Reason API](https://apis.io/apis/weclapp/weclapp-pickcheckreason-api/) — The pickCheckReason API from weclapp, for pickcheckreason.
- [weclapp Place Of Service API](https://apis.io/apis/weclapp/weclapp-placeofservice-api/) — The placeOfService API from weclapp, for placeofservice.
- [weclapp Price Calculation Parameter API](https://apis.io/apis/weclapp/weclapp-pricecalculationparameter-api/) — The priceCalculationParameter API from weclapp, for pricecalculationparameter.
- [weclapp Production Order API](https://apis.io/apis/weclapp/weclapp-productionorder-api/) — The productionOrder API from weclapp, for productionorder.
- [weclapp Production Work Schedule API](https://apis.io/apis/weclapp/weclapp-productionworkschedule-api/) — The productionWorkSchedule API from weclapp, for productionworkschedule.
- [weclapp Production Work Schedule Assignment API](https://apis.io/apis/weclapp/weclapp-productionworkscheduleassignment-api/) — The productionWorkScheduleAssignment API from weclapp, for productionworkscheduleassignment.
- [weclapp Project Order Status Page API](https://apis.io/apis/weclapp/weclapp-projectorderstatuspage-api/) — The projectOrderStatusPage API from weclapp, for projectorderstatuspage.
- [weclapp Property Translation API](https://apis.io/apis/weclapp/weclapp-propertytranslation-api/) — The propertyTranslation API from weclapp, for propertytranslation.
- [weclapp Purchase Invoice API](https://apis.io/apis/weclapp/weclapp-purchaseinvoice-api/) — The purchaseInvoice API from weclapp, for purchaseinvoice.
- [weclapp Purchase Open Item API](https://apis.io/apis/weclapp/weclapp-purchaseopenitem-api/) — The purchaseOpenItem API from weclapp, for purchaseopenitem.
- [weclapp Purchase Order Request API](https://apis.io/apis/weclapp/weclapp-purchaseorderrequest-api/) — The purchaseOrderRequest API from weclapp, for purchaseorderrequest.
- [weclapp Purchase Requisition API](https://apis.io/apis/weclapp/weclapp-purchaserequisition-api/) — The purchaseRequisition API from weclapp, for purchaserequisition.
- [weclapp Rebate API](https://apis.io/apis/weclapp/weclapp-rebate-api/) — The rebate API from weclapp, for rebate.
- [weclapp Record Emailing Rule API](https://apis.io/apis/weclapp/weclapp-recordemailingrule-api/) — The recordEmailingRule API from weclapp, for recordemailingrule.
- [weclapp Region API](https://apis.io/apis/weclapp/weclapp-region-api/) — The region API from weclapp, for region.
- [weclapp Reminder API](https://apis.io/apis/weclapp/weclapp-reminder-api/) — The reminder API from weclapp, for reminder.
- [weclapp Remote Print Job API](https://apis.io/apis/weclapp/weclapp-remoteprintjob-api/) — The remotePrintJob API from weclapp, for remoteprintjob.
- [weclapp Sales Channel API](https://apis.io/apis/weclapp/weclapp-saleschannel-api/) — The salesChannel API from weclapp, for saleschannel.
- [weclapp Sales Channel Accounting Data API](https://apis.io/apis/weclapp/weclapp-saleschannelaccountingdata-api/) — The salesChannelAccountingData API from weclapp, for saleschannelaccountingdata.
- [weclapp Sales Invoice API](https://apis.io/apis/weclapp/weclapp-salesinvoice-api/) — The salesInvoice API from weclapp, for salesinvoice.
- [weclapp Sales Open Item API](https://apis.io/apis/weclapp/weclapp-salesopenitem-api/) — The salesOpenItem API from weclapp, for salesopenitem.
- [weclapp Sales Order API](https://apis.io/apis/weclapp/weclapp-salesorder-api/) — The salesOrder API from weclapp, for salesorder.
- [weclapp Sales Stage API](https://apis.io/apis/weclapp/weclapp-salesstage-api/) — The salesStage API from weclapp, for salesstage.
- [weclapp Sales Team API](https://apis.io/apis/weclapp/weclapp-salesteam-api/) — The salesTeam API from weclapp, for salesteam.
- [weclapp Sector API](https://apis.io/apis/weclapp/weclapp-sector-api/) — The sector API from weclapp, for sector.
- [weclapp Sepa Direct Debit Mandate API](https://apis.io/apis/weclapp/weclapp-sepadirectdebitmandate-api/) — The sepaDirectDebitMandate API from weclapp, for sepadirectdebitmandate.
- [weclapp Serial Number API](https://apis.io/apis/weclapp/weclapp-serialnumber-api/) — The serialNumber API from weclapp, for serialnumber.
- [weclapp Service Quota API](https://apis.io/apis/weclapp/weclapp-servicequota-api/) — The serviceQuota API from weclapp, for servicequota.
- [weclapp Shelf API](https://apis.io/apis/weclapp/weclapp-shelf-api/) — The shelf API from weclapp, for shelf.
- [weclapp Shipment Method API](https://apis.io/apis/weclapp/weclapp-shipmentmethod-api/) — The shipmentMethod API from weclapp, for shipmentmethod.
- [weclapp Shipment Return Assessment API](https://apis.io/apis/weclapp/weclapp-shipmentreturnassessment-api/) — The shipmentReturnAssessment API from weclapp, for shipmentreturnassessment.
- [weclapp Shipment Return Error API](https://apis.io/apis/weclapp/weclapp-shipmentreturnerror-api/) — The shipmentReturnError API from weclapp, for shipmentreturnerror.
- [weclapp Shipment Return Reason API](https://apis.io/apis/weclapp/weclapp-shipmentreturnreason-api/) — The shipmentReturnReason API from weclapp, for shipmentreturnreason.
- [weclapp Shipment Return Rectification API](https://apis.io/apis/weclapp/weclapp-shipmentreturnrectification-api/) — The shipmentReturnRectification API from weclapp, for shipmentreturnrectification.
- [weclapp Shipping Carrier API](https://apis.io/apis/weclapp/weclapp-shippingcarrier-api/) — The shippingCarrier API from weclapp, for shippingcarrier.
- [weclapp Storage Location API](https://apis.io/apis/weclapp/weclapp-storagelocation-api/) — The storageLocation API from weclapp, for storagelocation.
- [weclapp Storage Place API](https://apis.io/apis/weclapp/weclapp-storageplace-api/) — The storagePlace API from weclapp, for storageplace.
- [weclapp Storage Place Blocking Reason API](https://apis.io/apis/weclapp/weclapp-storageplaceblockingreason-api/) — The storagePlaceBlockingReason API from weclapp, for storageplaceblockingreason.
- [weclapp Storage Place Size API](https://apis.io/apis/weclapp/weclapp-storageplacesize-api/) — The storagePlaceSize API from weclapp, for storageplacesize.
- [weclapp System API](https://apis.io/apis/weclapp/weclapp-system-api/) — The system API from weclapp, for system.
- [weclapp Tag API](https://apis.io/apis/weclapp/weclapp-tag-api/) — The tag API from weclapp, for tag.
- [weclapp Task API](https://apis.io/apis/weclapp/weclapp-task-api/) — The task API from weclapp, for task.
- [weclapp Task List API](https://apis.io/apis/weclapp/weclapp-tasklist-api/) — The taskList API from weclapp, for tasklist.
- [weclapp Task Template API](https://apis.io/apis/weclapp/weclapp-tasktemplate-api/) — The taskTemplate API from weclapp, for tasktemplate.
- [weclapp Tax API](https://apis.io/apis/weclapp/weclapp-tax-api/) — The tax API from weclapp, for tax.
- [weclapp Tax Determination Rule API](https://apis.io/apis/weclapp/weclapp-taxdeterminationrule-api/) — The taxDeterminationRule API from weclapp, for taxdeterminationrule.
- [weclapp Term Of Payment API](https://apis.io/apis/weclapp/weclapp-termofpayment-api/) — The termOfPayment API from weclapp, for termofpayment.
- [weclapp Ticket API](https://apis.io/apis/weclapp/weclapp-ticket-api/) — The ticket API from weclapp, for ticket.
- [weclapp Ticket Assignment Rule API](https://apis.io/apis/weclapp/weclapp-ticketassignmentrule-api/) — The ticketAssignmentRule API from weclapp, for ticketassignmentrule.
- [weclapp Ticket Category API](https://apis.io/apis/weclapp/weclapp-ticketcategory-api/) — The ticketCategory API from weclapp, for ticketcategory.
- [weclapp Ticket Channel API](https://apis.io/apis/weclapp/weclapp-ticketchannel-api/) — The ticketChannel API from weclapp, for ticketchannel.
- [weclapp Ticket Faq API](https://apis.io/apis/weclapp/weclapp-ticketfaq-api/) — The ticketFaq API from weclapp, for ticketfaq.
- [weclapp Ticket Pooling Group API](https://apis.io/apis/weclapp/weclapp-ticketpoolinggroup-api/) — The ticketPoolingGroup API from weclapp, for ticketpoolinggroup.
- [weclapp Ticket Priority API](https://apis.io/apis/weclapp/weclapp-ticketpriority-api/) — The ticketPriority API from weclapp, for ticketpriority.
- [weclapp Ticket Service Level Agreement API](https://apis.io/apis/weclapp/weclapp-ticketservicelevelagreement-api/) — The ticketServiceLevelAgreement API from weclapp, for ticketservicelevelagreement.
- [weclapp Ticket Status API](https://apis.io/apis/weclapp/weclapp-ticketstatus-api/) — The ticketStatus API from weclapp, for ticketstatus.
- [weclapp Ticket Type API](https://apis.io/apis/weclapp/weclapp-tickettype-api/) — The ticketType API from weclapp, for tickettype.
- [weclapp Time Record API](https://apis.io/apis/weclapp/weclapp-timerecord-api/) — The timeRecord API from weclapp, for timerecord.
- [weclapp Title API](https://apis.io/apis/weclapp/weclapp-title-api/) — The title API from weclapp, for title.
- [weclapp Translation API](https://apis.io/apis/weclapp/weclapp-translation-api/) — The translation API from weclapp, for translation.
- [weclapp Transportation Order API](https://apis.io/apis/weclapp/weclapp-transportationorder-api/) — The transportationOrder API from weclapp, for transportationorder.
- [weclapp Unit API](https://apis.io/apis/weclapp/weclapp-unit-api/) — The unit API from weclapp, for unit.
- [weclapp User API](https://apis.io/apis/weclapp/weclapp-user-api/) — # Endpoint managing application users This endpoint provides access to application users. ## Property semantics - `superUser`: Reserved for automated…
- [weclapp Variant Article API](https://apis.io/apis/weclapp/weclapp-variantarticle-api/) — The variantArticle API from weclapp, for variantarticle.
- [weclapp Variant Article Attribute API](https://apis.io/apis/weclapp/weclapp-variantarticleattribute-api/) — The variantArticleAttribute API from weclapp, for variantarticleattribute.
- [weclapp Variant Article Variant API](https://apis.io/apis/weclapp/weclapp-variantarticlevariant-api/) — The variantArticleVariant API from weclapp, for variantarticlevariant.
- [weclapp Warehouse API](https://apis.io/apis/weclapp/weclapp-warehouse-api/) — The warehouse API from weclapp, for warehouse.
- [weclapp Warehouse Stock API](https://apis.io/apis/weclapp/weclapp-warehousestock-api/) — The warehouseStock API from weclapp, for warehousestock.
- [weclapp Warehouse Stock Movement API](https://apis.io/apis/weclapp/weclapp-warehousestockmovement-api/) — The warehouseStockMovement API from weclapp, for warehousestockmovement.
- [weclapp Webhook API](https://apis.io/apis/weclapp/weclapp-webhook-api/) — The webhook API from weclapp, for webhook.
- [weclapp Weclapp Os API](https://apis.io/apis/weclapp/weclapp-weclappos-api/) — The weclappOs API from weclapp, for weclappos.
- [weclapp Working Time Rule API](https://apis.io/apis/weclapp/weclapp-workingtimerule-api/) — The workingTimeRule API from weclapp, for workingtimerule.
- [weclapp Work Schedule Profile API](https://apis.io/apis/weclapp/weclapp-workscheduleprofile-api/) — The workScheduleProfile API from weclapp, for workscheduleprofile.
- [weclapp Payment Method API](https://apis.io/apis/weclapp/weclapp-payment-method-api/) — The Payment Method API from weclapp, for payment method.
- [weclapp User Role API](https://apis.io/apis/weclapp/weclapp-user-role-api/) — The User Role API from weclapp, for user role.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Weclapp Webhooks](https://apis.io/asyncapis/weclapp/weclapp-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [weclapp Agentic Access](https://apis.io/agentic-access/weclapp/weclapp-agentic-access/)

#### JSON Schema (125)

The data models the API reads and writes.

- [absenceType](https://apis.io/schemas/weclapp/weclapp-absence-type/)
- [accountingTransaction](https://apis.io/schemas/weclapp/weclapp-accounting-transaction/)
- [approval](https://apis.io/schemas/weclapp/weclapp-approval/)
- [approvalGroup](https://apis.io/schemas/weclapp/weclapp-approval-group/)
- [approvalRule](https://apis.io/schemas/weclapp/weclapp-approval-rule/)
- [archivedEmail](https://apis.io/schemas/weclapp/weclapp-archived-email/)
- [Article](https://apis.io/schemas/weclapp/weclapp-article/)
- [articleCategory](https://apis.io/schemas/weclapp/weclapp-article-category/)
- [articleItemGroup](https://apis.io/schemas/weclapp/weclapp-article-item-group/)
- [ArticleList](https://apis.io/schemas/weclapp/weclapp-article-list/)
- [articleSupplySource](https://apis.io/schemas/weclapp/weclapp-article-supply-source/)
- [attendance](https://apis.io/schemas/weclapp/weclapp-attendance/)
- [bankAccount](https://apis.io/schemas/weclapp/weclapp-bank-account/)
- [bankTransaction](https://apis.io/schemas/weclapp/weclapp-bank-transaction/)
- [batchBookingRecord](https://apis.io/schemas/weclapp/weclapp-batch-booking-record/)
- [batchNumber](https://apis.io/schemas/weclapp/weclapp-batch-number/)
- [blanketPurchaseOrder](https://apis.io/schemas/weclapp/weclapp-blanket-purchase-order/)
- [blanketSalesOrder](https://apis.io/schemas/weclapp/weclapp-blanket-sales-order/)
- [businessHolidays](https://apis.io/schemas/weclapp/weclapp-business-holidays/)
- [calendar](https://apis.io/schemas/weclapp/weclapp-calendar/)
- [calendarEvent](https://apis.io/schemas/weclapp/weclapp-calendar-event/)
- [calendarImportResult](https://apis.io/schemas/weclapp/weclapp-calendar-import-result/)
- [campaign](https://apis.io/schemas/weclapp/weclapp-campaign/)
- [campaignParticipant](https://apis.io/schemas/weclapp/weclapp-campaign-participant/)
- [cashAccount](https://apis.io/schemas/weclapp/weclapp-cash-account/)
- …and 100 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Weclapp Context](https://apis.io/jsonld/weclapp/weclapp-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [weclapp REST API](https://apis.io/collections/weclapp/open-weclapp/)
- [weclapp REST Article API](https://apis.io/collections/weclapp/open-weclapp-article-api/)
- [weclapp REST Article Customer API](https://apis.io/collections/weclapp/open-weclapp-customer-api/)
- [weclapp REST Article Purchase Order API](https://apis.io/collections/weclapp/open-weclapp-purchase-order-api/)
- [weclapp REST Article Quotation API](https://apis.io/collections/weclapp/open-weclapp-quotation-api/)
- [weclapp REST Article Sales Invoice API](https://apis.io/collections/weclapp/open-weclapp-sales-invoice-api/)
- [weclapp REST Article Sales Order API](https://apis.io/collections/weclapp/open-weclapp-sales-order-api/)
- [weclapp REST Article Shipment API](https://apis.io/collections/weclapp/open-weclapp-shipment-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [weclapp API Rules](https://apis.io/rules/weclapp/weclapp-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [weclapp Authentication](https://apis.io/security/weclapp/weclapp-authentication/)
- [weclapp Domain Security](https://apis.io/security/weclapp/weclapp-domain-security/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [weclapp Plans Pricing](https://apis.io/plans/weclapp/weclapp-plans-pricing/)
- [weclapp Price Estimates](https://apis.io/plans/weclapp/weclapp-price-estimates/)

#### Rate limits (1)

Published request limits.

- [weclapp Rate Limits](https://apis.io/rate-limits/weclapp/weclapp-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [weclapp Finops](https://apis.io/finops/weclapp/weclapp-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.weclapp.com/)
- [Documentation](https://www.weclapp.com/api/)
- [Pricing](https://www.weclapp.com/en/pricing/)
- [Changelog](https://doc.weclapp.com/changelog/)
- [Blog](https://www.weclapp.com/de/blog/)
- [Privacy policy](https://www.weclapp.com/de/datenschutz/)
- [GitHub](https://github.com/weclapp)

## API Evangelist rating

**Kin Score 33.0** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 51.8 |
| Contract governance | 13.6 |
| Operational transparency | 4.8 |
| Developer ergonomics | 32.1 |
| Access clarity | 34.0 |

**Agent readiness 24.7** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/weclapp/](https://apis.io/providers/weclapp/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for weclapp: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/weclapp/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
