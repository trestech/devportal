---
layout: api_page
title: "PaymentSearch"
description: "Search payments based on filters"
assembly_version: "1.8.6.6"
---

Search payments based on filters.

See: [ClientPayment](ClientPayment.html), [SupplierPayment](SupplierPayment.html), [OtherPayment](OtherPayment.html)

Permission Areas: ClientPayment, SupplierPayment, OtherPayment

| Column | Type | Size | Table | Description |
| ------ | ---- | ---- | ----- | ----------- |
| `recNo` | `long` |  | `payment` | 
| `tagRecNo` | `long` |  | `payment` | 
| `tagName` | `string` | 64 | `payment` | 
| `tagValue` | `string` | 1024 | `payment` | 
| `tags` | `string` |  | `payment` | 
| `summaryCount` | `int` |  | `payment` | 
| `createDateTime` | `DateTimeOffset` |  | `payment` | 
| `lastModifiedDateTime` | `DateTimeOffset` |  | `payment` | 
| `profileType` | `short` |  | `payment` | Client = 1, Supplier = 2, Other = 3
| `profileRecNo` | `long` |  | `payment` | 
| `profileName` | `string` | 256 | `payment` | 
| `amount` | `long` |  | `payment` | 
| `paymentDate` | `Date` |  | `payment` | 
| `payType` | `short` |  | `payment` | Received = 1, Made = 2
| `method` | `short` |  | `payment` | Cash = 1, Check = 2, EFT = 3, CreditCard = 4, Other = 99
| `bankRecNo` | `long` |  | `payment` | 
| `bankName` | `string` | 64 | `payment` | 
| `agencyProcessed` | `bool` |  | `payment` | 
| `cardNumber` | `string` | 64 | `payment` | 
| `nameOnCard` | `string` | 64 | `payment` | 
| `checkNumber` | `long` |  | `payment` | 
| `reservationRecNo` | `long` |  | `paymentDetail` | 
| `reservationAmount` | `long` |  | `paymentDetail` | 
| `voided` | `bool` |  | `payment` | 
| `accountingEntryRecNo` | `long` |  | `payment` | 
| `remarks` | `string` | 256 | `payment` | 
| `dateCleared` | `Date` |  | `payment` | 
| `agencyCardRecNo` | `long` |  | `payment` | 
| `agencyCardName` | `string` | 512 | `payment` | 
| `bankTransactionRecNo` | `long` |  | `payment` | 
| `paidBy` | `short` |  | `payment` | Client = 1, Supplier = 2, Other = 3, Agency = 4
| `paidTo` | `short` |  | `payment` | Client = 1, Supplier = 2, Other = 3, Agency = 4
| `bankCurrencyCode` | `string` | 3 | `payment` | 
| `equivalentAmount` | `long` |  | `payment` | 
| `Trip_recNo` | `long` |  | `payment` | 
| `Trip_tagRecNo` | `long` |  | `payment` | 
| `Trip_tagName` | `string` | 64 | `payment` | 
| `Trip_tagValue` | `string` | 1024 | `payment` | 
| `Trip_tags` | `string` |  | `payment` | 
| `Trip_createDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_lastModifiedDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_name` | `string` | 256 | `payment` | 
| `Trip_startDateTime` | `DateTime` |  | `payment` | 
| `Trip_startDateTargetTravelDate` | `DateTime` |  | `payment` | 
| `Trip_endDateTime` | `DateTime` |  | `payment` | 
| `Trip_targetTravelDate` | `Date` |  | `payment` | 
| `Trip_clientProfileRecNo` | `long` |  | `payment` | 
| `Trip_clientProfileName` | `string` | 256 | `payment` | 
| `Trip_clientProfileInfoName` | `string` | 256 | `payment` | 
| `Trip_advisorProfileRecNo` | `long` |  | `payment` | 
| `Trip_advisorProfileName` | `string` | 256 | `payment` | 
| `Trip_advisorProfileId` | `string` | 32 | `payment` | 
| `Trip_remarks` | `string` | 256 | `payment` | TripSearch.Remarks column deprecated
| `Trip_advisorRemarks` | `string` | 256 | `payment` | TripSearch.AdvisorRemarks column deprecated
| `Trip_cancelled` | `bool` |  | `payment` | 
| `Trip_destinations` | `string` |  | `payment` | 
| `Trip_destinationRecNo` | `long` |  | `payment` | 
| `Trip_destinationName` | `string` | 64 | `payment` | 
| `Trip_destinationRegionRecNo` | `long` |  | `payment` | 
| `Trip_destinationRegionName` | `string` | 64 | `payment` | 
| `Trip_branchRecNo` | `long` |  | `payment` | 
| `Trip_branchName` | `string` | 64 | `payment` | 
| `Trip_tripRecordLocator` | `string` | 32 | `payment` | 
| `Trip_visibility` | `short` |  | `payment` | 
| `Trip_tripTotalFare` | `long` |  | `payment` | 
| `Trip_tripCommissionAmount` | `long` |  | `payment` | 
| `Trip_tripClientBalance` | `long` |  | `payment` | 
| `Trip_tripInternalRemarks` | `string` |  | `payment` | 
| `Trip_reservationRecNo` | `long` |  | `payment` | 
| `Trip_reservationTagRecNo` | `long` |  | `payment` | 
| `Trip_reservationTagName` | `string` | 64 | `payment` | 
| `Trip_reservationTagValue` | `string` | 1024 | `payment` | 
| `Trip_reservationTags` | `string` |  | `payment` | 
| `Trip_reservationSupplierProfileRecNo` | `long` |  | `payment` | 
| `Trip_reservationSupplierProfileName` | `string` | 256 | `payment` | 
| `Trip_reservationSupplierProfileInfoName` | `string` | 256 | `payment` | 
| `Trip_reservationCommisionTriggerIndex` | `short` |  | `payment` | BookingDate = 1, DepartDate = 2, ReturnDate = 3, FinalPayDate = 4
| `Trip_reservationCommisionTriggerDaysOffset` | `short` |  | `payment` | 
| `Trip_reservationClientBalance` | `long` |  | `payment` | 
| `Trip_reservationSupplierBalance` | `long` |  | `payment` | 
| `Trip_reservationTrackClientPayments` | `bool` |  | `payment` | 
| `Trip_reservationStatus` | `short` |  | `payment` | Pending = 1, Confirmed = 2, Cancelled = 3, Voided = 4
| `Trip_reservationTravelCategoryRecNo` | `short` |  | `payment` | Air = 1, Hotel = 2, Car = 3, Cruise = 4, Tour = 5, Rail = 6, Transfer = 7, Insurance = 8, ServiceFee = 9, Excursion = 10, ClientVoucher = 11, GiftCertificate = 12, SupplierVoucher = 13, Misc = 99
| `Trip_reservationTravelCategoryName` | `string` | 32 | `payment` | 
| `Trip_reservationTravelSubCategoryRecNo` | `long` |  | `payment` | 
| `Trip_reservationTravelSubCategoryName` | `string` | 64 | `payment` | 
| `Trip_reservationTotalFare` | `long` |  | `payment` | 
| `Trip_reservationCommissionAmount` | `long` |  | `payment` | 
| `Trip_reservationCommissionRate` | `short` |  | `payment` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationBaseFare` | `long` |  | `payment` | 
| `Trip_reservationTaxAmount` | `long` |  | `payment` | 
| `Trip_reservationHighFare` | `long` |  | `payment` | 
| `Trip_reservationLowFare` | `long` |  | `payment` | 
| `Trip_reservationBookDateTime` | `DateTime` |  | `payment` | 
| `Trip_reservationStartDateTime` | `DateTime` |  | `payment` | 
| `Trip_reservationEndDateTime` | `DateTime` |  | `payment` | 
| `Trip_reservationConfirmationNo` | `string` | 64 | `payment` | 
| `Trip_reservationGroupBookingNumber` | `string` | 16 | `payment` | 
| `Trip_reservationRecordLocator` | `string` | 32 | `payment` | 
| `Trip_reservationDepositRecNo` | `long` |  | `payment` | 
| `Trip_reservationDepositDueDate` | `Date` |  | `payment` | Since reservations can now have multiple deposits, column will reflect earliest deposit that meets specified criteria
| `Trip_reservationDepositDueAmount` | `long` |  | `payment` | Since reservations can now have multiple deposits, column will reflect earliest deposit that meets specified criteria
| `Trip_reservationDepositCompleted` | `DateTimeOffset` |  | `payment` | 
| `Trip_reservationFinalPayDueDate` | `Date` |  | `payment` | 
| `Trip_reservationARCBSPNumber` | `int` |  | `payment` | 
| `Trip_reservationProviderProfileRecNo` | `long` |  | `payment` | 
| `Trip_reservationProviderProfileName` | `string` | 256 | `payment` | 
| `Trip_reservationProviderProfileInfoName` | `string` | 256 | `payment` | 
| `Trip_reservationTicketNo` | `long` |  | `payment` | 
| `Trip_reservationEndingTicketNo` | `long` |  | `payment` | 
| `Trip_reservationConfirmationNumber` | `string` | 64 | `payment` | TripSearch.ReservationConfirmationNumber column deprecated; use TripSearch.ReservationConfirmationNo instead
| `Trip_reservationConfirmationTicketNo` | `string` | 64 | `payment` | 
| `Trip_reservationConfirmedDateTime` | `DateTime` |  | `payment` | 
| `Trip_reservationPromoId` | `string` | 256 | `payment` | 
| `Trip_reservationSource` | `string` | 32 | `payment` | 
| `Trip_reservationPrimaryTravelerRecNo` | `long` |  | `payment` | 
| `Trip_reservationPrimaryTravelerName` | `string` | 256 | `payment` | 
| `Trip_reservationTravelerName` | `string` |  | `payment` | 
| `Trip_reservationTicketType` | `short` |  | `payment` | Normal = 1, ExchangeAddCollect = 2, ExchangeRefund = 3, CreditMemo = 4, DebitMemo = 5, TAAD = 6
| `Trip_reservationOriginalTicketNo` | `long` |  | `payment` | 
| `Trip_reservationCommissionDatePayable` | `Date` |  | `payment` | 
| `Trip_reservationCreateDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_reservationLastModifiedDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_reservationMarkupDiscount` | `long` |  | `payment` | 
| `Trip_reservationItineraryRemarks` | `string` |  | `payment` | ReservationItineraryRemarks column is being deprecated. Use ReservationRemarks instead.
| `Trip_reservationRemarks` | `string` |  | `payment` | 
| `Trip_reservationForeignCurrencyCode` | `string` | 3 | `payment` | 
| `Trip_reservationForeignTotalFare` | `long` |  | `payment` | 
| `Trip_reservationForeignCommissionAmount` | `long` |  | `payment` | 
| `Trip_reservationForeignConversionRate` | `int` |  | `payment` | Percentage values have an implied 4 digits after the decimal point. A value of 0.2512 == 25.12% is represented as 251200
| `Trip_reservationGstVatOnCommissionAmount` | `long` |  | `payment` | 
| `Trip_reservationGstVatOnCommissionOverride` | `bool` |  | `payment` | 
| `Trip_reservationGstVatOnCommissionRate` | `int` |  | `payment` | Percentage values have an implied 4 digits after the decimal point. A value of 0.2512 == 25.12% is represented as 251200
| `Trip_reservationTotalGstVatTaxAmount` | `long` |  | `payment` | 
| `Trip_reservationUnitDescription` | `string` |  | `payment` | 
| `Trip_reservationNumberOfUnits` | `short` |  | `payment` | 
| `Trip_tripActionRecNo` | `long` |  | `payment` | 
| `Trip_tripActionItemTriggerIndex` | `short` |  | `payment` | FixedDate = 1, StartDate = 2, EndDate = 3, TargetTravelDate = 4, CreateDate = 5, EarliestBookingDate = 6, EarliestDepositDate = 7, EarliestFinalPayDate = 8
| `Trip_tripActionItemDate` | `Date` |  | `payment` | 
| `Trip_tripActionItemTriggerFixedDate` | `Date` |  | `payment` | 
| `Trip_tripActionItemDescription` | `string` |  | `payment` | 
| `Trip_tripActionItemCompleted` | `DateTimeOffset` |  | `payment` | 
| `Trip_tripActionItemAssignedToAppUserRecNo` | `long` |  | `payment` | 
| `Trip_tripActionItemAssignedToAppUserId` | `string` | 64 | `payment` | 
| `Trip_reservationAdvisorRecNo` | `long` |  | `payment` | 
| `Trip_reservationAdvisorProfileRecNo` | `long` |  | `payment` | 
| `Trip_reservationAdvisorProfileName` | `string` | 256 | `payment` | 
| `Trip_reservationAdvisorProfileId` | `string` | 32 | `payment` | 
| `Trip_reservationAdvisorCommissionAmount` | `long` |  | `payment` | 
| `Trip_reservationAdvisorCommissionRate` | `short` |  | `payment` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationAdvisorReconciliationRecNo` | `long` |  | `payment` | 
| `Trip_reservationAdvisorReconciliationDate` | `Date` |  | `payment` | 
| `Trip_reservationAdvisorDefaultCommissionRate` | `short` |  | `payment` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationAdvisorDefaultCommissionAmount` | `long` |  | `payment` | 
| `Trip_reservationAccountingEntryRecNo` | `long` |  | `payment` | 
| `Trip_reservationAccountingEntryCreateDate` | `Date` |  | `payment` | 
| `Trip_reservationTravelerRecNo` | `long` |  | `payment` | 
| `Trip_reservationAdvisorsDatePayable` | `Date` |  | `payment` | 
| `Trip_tripPaymentAuthorizationRecNo` | `long` |  | `payment` | 
| `Trip_tripPaymentAuthorizationStatus` | `short` |  | `payment` | Pending = 1, Authorized = 2, Expired = 3
| `Trip_tripPaymentAuthorizationCreateDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_tripPaymentAuthorizationExpirationDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_reservationSupplierPaymentTotal` | `long` |  | `payment` | 
| `Trip_reservationClientPaymentTotal` | `long` |  | `payment` | 
| `Trip_tripDocumentAcknowledgementRecNo` | `long` |  | `payment` | 
| `Trip_tripDocumentAcknowledgementStatus` | `short` |  | `payment` | Pending = 1, Acknowledged = 2, Expired = 3
| `Trip_tripDocumentAcknowledgementCreateDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_tripDocumentAcknowledgementAcknowledgeByDateTime` | `DateTimeOffset` |  | `payment` | 
| `Trip_tripDocumentAcknowledgementDocumentTemplateRecNo` | `long` |  | `payment` | 
| `Trip_tripWarningMessages` | `string` |  | `payment` | 
| `Trip_reservationWarningMessages` | `string` |  | `payment` | 
| `Trip_reservationFareSavings` | `long` |  | `payment` | 
| `Trip_reservationFareLoss` | `long` |  | `payment` | 
| `Trip_reservationAirItinerary` | `string` | 128 | `payment` | 
| `Trip_reservationAirIndicator` | `short` |  | `payment` | Domestic = 1, International = 2, Transborder = 3

| Parameter | Type | Linked Column | Description |
| --------- | ---- | ------------- | ----------- |
| `recNo [inherited]` | [`NumSearchParam`](NumSearchParam) | `recNo` | 
| `skipLookup [inherited]` | `bool` |  | 
| `readOnlyIntent [inherited]` | `bool` |  | 
| `startingRow [inherited]` | `long` |  | 
| `rowCount [inherited]` | `long` |  | 
| `topRows [inherited]` | `long` |  | 
| `distinct [inherited]` | `bool` |  | 
| `createDateTimeFrom [inherited]` | `DateTimeUTCSearchParam` |  | 
| `createDateTimeTo [inherited]` | `DateTimeUTCSearchParam` |  | 
| `modifiedDateTimeFrom [inherited]` | `DateTimeUTCSearchParam` |  | 
| `modifiedDateTimeTo [inherited]` | `DateTimeUTCSearchParam` |  | 
| `includeCols [inherited]` | `string[]` |  | 
| `includeColsExtended [inherited]` | `includeColsExtended[]` |  | 
| `baseUrl [inherited]` | `string` |  | 
| `reportFormat [inherited]` | `bool` |  | 
| `reportName [inherited]` | `string` |  | 
| `queryOptimizerFlags [inherited]` | [`int<int>`] |  | Recompile = 1
| `priority [inherited]` | `long` |  | 
| `tags [inherited]` | `TagsSearchParams[]` |  | 
| `profileType` | [`short<short>`] | `profileType` | Client = 1, Supplier = 2, Other = 3
| `tripRecNo` | [`NumSearchParam`](NumSearchParam) |  | 
| `reservationRecNo` | [`NumSearchParam`](NumSearchParam) | `reservationRecNo` | 
| `paymentDateFrom` | `DateSearchParam` | `paymentDate` | 
| `paymentDateTo` | `DateSearchParam` | `paymentDate` | 
| `clientProfileRecNo` | [`NumSearchParam`](NumSearchParam) | `profileRecNo` | 
| `supplierProfileRecNo` | [`NumSearchParam`](NumSearchParam) | `profileRecNo` | 
| `otherProfileRecNo` | [`NumSearchParam`](NumSearchParam) | `profileRecNo` | 
| `payType` | [`short<short>`] |  | Received = 1, Made = 2
| `method` | `EnumSearchParam<Method>` | `method` | Cash = 1, Check = 2, EFT = 3, CreditCard = 4, Other = 99
| `bankRecNo` | [`NumSearchParam`](NumSearchParam) | `bankRecNo` | 
| `agencyProcessed` | `bool` | `agencyProcessed` | 
| `voided` | `bool` | `voided` | 
| `cleared` | `bool` | `dateCleared` | 
| `dateClearedFrom` | `DateSearchParam` | `dateCleared` | 
| `dateClearedTo` | `DateSearchParam` | `dateCleared` | 
| `bankTransactionRecNo` | [`NumSearchParam`](NumSearchParam) | `bankTransactionRecNo` | 
| `paidBy` | [`short<short>`] |  | Client = 1, Supplier = 2, Other = 3, Agency = 4
| `paidTo` | [`short<short>`] |  | Client = 1, Supplier = 2, Other = 3, Agency = 4
| `amount` | [`NumSearchParam`](NumSearchParam) | `amount` | 
| `agencyCardRecNo` | [`NumSearchParam`](NumSearchParam) | `agencyCardRecNo` | 
| `cardNumber` | [`StringSearchParam`](StringSearchParam) | `cardNumber` | 
| `checkNumberFrom` | [`NumSearchParam`](NumSearchParam) | `checkNumber` | 
| `checkNumberTo` | [`NumSearchParam`](NumSearchParam) | `checkNumber` | 
| `tripSearchParams` | `TripSearchParams` |  | 

| Status code | Description |
| ----------- | ----------- |
| 200 | Ok |
| 401 | Unauthorized |
| 403 | Forbidden |


