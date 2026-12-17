---
layout: api_page
title: "Agency"
description: ""
assembly_version: "1.8.6.6"
---



| Column | Type | Size | Flags | Table | Description |
| ------ | ---- | ---- | ----- | ----- | ----------- |
| `recNo` | `int` |  | PKey | `agency` | 
| `name` | `string` | 256 |  | `agency` | 
| `alias` | `string` | 64 |  | `agency` | 
| `uniqueId` | `string` | 64 | InsertOnly | `agency` | 
| `phone` | `string` | 256 |  | `agency` | 
| `email` | `string` | 256 |  | `agency` | 
| `street1` | `string` | 128 |  | `agency` | 
| `street2` | `string` | 128 |  | `agency` | 
| `city` | `string` | 64 |  | `agency` | 
| `stateProvince` | `string` | 32 |  | `agency` | 
| `zipPostalCode` | `string` | 16 |  | `agency` | 
| `country` | `string` | 4 |  | `agency` | 
| `headerInfo` | `string` | 512 |  | `agency` | 
| `logoData` | `byte[]` |  | ReadOnly, Deprecated | `agency` | Obsolete. Use LogoAttachment instead.
| `itineraryRemarks` | `string` |  | Deprecated | `agency` | Obsolete. Use AgencyRemarks instead.
| `supplierStatementRemarks` | `string` |  | Deprecated | `agency` | Obsolete. Use AgencyRemarks instead.
| `merchantId` | `string` | 64 | Deprecated | `agency` | Obsolete.
| `merchantUserName` | `string` | 64 | Deprecated | `agency` | Obsolete. Use AppFeature(3).Data instead.
| `merchantPassword` | `string` | 256 | Deprecated | `agency` | Obsolete. Use AppFeature(3).Token instead.
| `merchantMaxChargeAmount` | `long` |  |  | `agency` | 
| `clientFormToken` | `string` | 1024 | Deprecated | `agency` | Obsolete. Use AppFeature(4).Token instead.
| `accountingLockDate` | `Date` |  |  | `agency` | 
| `accountingLockReason` | `string` | 128 |  | `agency` | 
| `brandingColor` | `int` |  |  | `agency` | 
| `allowTresEmployeeLoginDateTime` | `DateTimeOffset` |  |  | `agency` | 
| `countryCodeNo` | `short` |  | InsertOnly | `agency` | US = 1, CA = 2
| `localCurrency` | `string` | 3 | ReadOnly | `agency` | 
| `tripStatementOptions` | `int` |  |  | `agency` | ShowTravelCategoryIcons = 1
| `gstVatCodes` | `string` | 128 |  | `agency` | 
| `logoAttachment_recNo` | `long` |  | Auto-Assign | `agency` | 
| `agencyAffiliationLink ` | table |  |  | `agency` | 
| `agency_recNo` | `int` |  | PKey, InsertOnly, FKey | `agencyAffiliationLink` | 
| `affiliation_recNo` | `short` |  | PKey, Required | `agencyAffiliationLink` | Tres = 1, Signature = 2, AmEx = 6, EnsembleCanada = 7, EnsembleUS = 8, MART = 9, MAST = 10, TravelLeaders = 12, Virtuoso = 13, WESTA = 14, TravelSaversUS = 15, TravelSaversCanada = 16, Axus = 23, Grasp = 24, CTS = 25, Toggle = 26
| `affiliationName` | `string` | 64 | ReadOnly | `agencyAffiliationLink` | 
| `id` | `string` | 128 |  | `agencyAffiliationLink` | 
| `indexNo` | `short` |  |  | `agencyAffiliationLink` | 
| `agencyAdvisorReconciliation ` | table |  |  | `agency` | 
| `agency_recNo` | `int` |  | PKey, InsertOnly, FKey | `agencyAdvisorReconciliation` | 
| `travelCategory_recNo` | `short` |  | PKey, Required, FKey | `agencyAdvisorReconciliation` | Air = 1, Hotel = 2, Car = 3, Cruise = 4, Tour = 5, Rail = 6, Transfer = 7, Insurance = 8, ServiceFee = 9, Excursion = 10, ClientVoucher = 11, GiftCertificate = 12, SupplierVoucher = 13, Misc = 99
| `paymentTrigger` | `short` |  | Required | `agencyAdvisorReconciliation` | AgencyPaidAndDeparted = 1, AgencyPaid = 2
| `accountingReference ` | table |  |  | `agency` | 
| `agency_recNo` | `int` |  | PKey, InsertOnly, FKey | `accountingReference` | 
| `type` | `short` |  | PKey, Required | `accountingReference` | None = 0, SupplierBalances = 2, UndepositedFunds = 3, CCProcessingBalances = 5, AgencyCCBalances = 6, BankAccount = 7, Sales = 8, CostOfSales = 9, RetainedEarnings = 10, GstVatPayable = 11, Other = 99
| `generalLedgerAccount_recNo` | `long` |  | FKey | `accountingReference` | 
| `accountingReferenceTravelCategory ` | table |  |  | `agency` | 
| `agency_recNo` | `int` |  | PKey, InsertOnly, FKey | `accountingReferenceTravelCategory` | 
| `type` | `short` |  | PKey, Required | `accountingReferenceTravelCategory` | None = 0, SupplierBalances = 2, UndepositedFunds = 3, CCProcessingBalances = 5, AgencyCCBalances = 6, BankAccount = 7, Sales = 8, CostOfSales = 9, RetainedEarnings = 10, GstVatPayable = 11, Other = 99
| `travelCategory_recNo` | `short` |  | PKey, Required | `accountingReferenceTravelCategory` | Air = 1, Hotel = 2, Car = 3, Cruise = 4, Tour = 5, Rail = 6, Transfer = 7, Insurance = 8, ServiceFee = 9, Excursion = 10, ClientVoucher = 11, GiftCertificate = 12, SupplierVoucher = 13, Misc = 99
| `generalLedgerAccount_recNo` | `long` |  | FKey | `accountingReferenceTravelCategory` | 
| `appFeature ` | table |  |  | `agency` | 
| `agency_recNo` | `int` |  | PKey, InsertOnly, FKey | `appFeature` | 
| `feature` | `short` |  | PKey, Required | `appFeature` | BankManagement = 1, GeneralLedger = 2, MerchantProcessing = 3, ClientForm = 4, GdsInterface = 5, ClientItin = 6, ESign = 7, PaymentAuthorization = 8, TravelerPortal = 9, TripProposal = 10, TripQuickAdd = 11, ConfirmationDocumentInterface = 12, DocumentAcknowledgement = 13, ItineraryImport = 14
| `enabled` | `bool` |  | Required | `appFeature` | 
| `flags` | `short` |  | Required | `appFeature` | 
| `token` | `string` | 1024 |  | `appFeature` | 
| `tokenExpireDateTime` | `DateTimeOffset` |  |  | `appFeature` | 
| `data` | `string` |  |  | `appFeature` | 
| `logoAttachment  [shared]` | table |  | Singleton | `agency` | 
| `recNo` | `long` |  | PKey, InsertOnly, FKey | `attachment` | 
| `type` | `short` |  | Required | `attachment` | Link = 1, File = 2
| `description` | `string` | 256 |  | `attachment` | 
| `fileNameLinkURL` | `string` | 256 | Required | `attachment` | 
| `fileData` | `byte[]` |  |  | `attachment` | 
| `size` | `int` |  |  | `attachment` | 
| `compressed` | `bool` |  |  | `attachment` | 
| `storeExternal` | `short` |  |  | `attachment` | Database = 0, PrivateStorage = 1, PublicStorage = 2
| `createDateTime` | `DateTimeOffset` |  | ReadOnly, Lookup | `attachment` | 
| `visibility` | `short` |  | Required | `attachment` | Public = 1, Private = 2, Internal = 3
| `directUrl` | `string` | 256 | ReadOnly | `attachment` | 
| `subType` | `short` |  | Required | `attachment` | Document = 1, Image = 2, Other = 3
| `imageCredit` | `string` | 256 |  | `attachment` | 
| `fieldRequirements ` | table |  |  | `agency` | 
| `agency_recNo` | `int` |  | PKey, InsertOnly, FKey | `fieldRequirements` | 
| `area` | `short` |  | PKey | `fieldRequirements` | ClientProfile = 7, Person = 12, Trip = 16, Reservation = 17
| `fieldNo` | `short` |  | PKey | `fieldRequirements` | 
| `agencyRemarks ` | table |  |  | `agency` | 
| `agency_recNo` | `int` |  | PKey, InsertOnly, FKey | `agencyRemarks` | 
| `remarks` | `string` |  | Required | `agencyRemarks` | 
| `viewOptions` | `int` |  | Required | `agencyRemarks` | None = 0, TripStatementFooter = 1, SupplierStatementFooter = 2, TripProposalHeader = 4, TripProposalSummary = 8, TripProposalFooter = 16, ClientItinHeader = 32
| `recNo` | `long` |  | PKey | `agencyRemarks` | 

| Status code | Description |
| ----------- | ----------- |
| 200 | Ok |
| 204 | No Content |
| 401 | Unauthorized |
| 403 | Forbidden |


