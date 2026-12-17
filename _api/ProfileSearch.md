---
layout: api_page
title: "ProfileSearch"
description: "ProfileSearch returns data for client, supplier, advisor and other profiles"
assembly_version: "1.8.6.6"
---

ProfileSearch returns data for client, supplier, advisor and other profiles.

User needs at least select permission for whichever type of profile being searched for. Results may be filtered if client or advisor permission includes OnlySelf (based on user's linked advisors) or if client permission or advisor permission includes OnlyBranch (based on user's branch).

See: [AdvisorProfile](AdvisorProfile.html), [ClientProfile](ClientProfile.html), [OtherProfile](OtherProfile.html), [SupplierProfile](SupplierProfile.html)

Permission Areas: AdvisorProfile, ClientProfile, OtherProfile, SupplierProfile

| Column | Type | Size | Table | Description |
| ------ | ---- | ---- | ----- | ----------- |
| `recNo` | `long` |  | `profile` | 
| `tagRecNo` | `long` |  | `profile` | 
| `tagName` | `string` | 64 | `profile` | 
| `tagValue` | `string` | 1024 | `profile` | 
| `tags` | `string` |  | `profile` | 
| `summaryCount` | `int` |  | `profile` | 
| `createDateTime` | `DateTimeOffset` |  | `profile` | 
| `lastModifiedDateTime` | `DateTimeOffset` |  | `profile` | 
| `name` | `string` | 256 | `profile` | 
| `uniqueId` | `string` | 64 | `profile` | 
| `profileType` | `short` |  | `profile` | Client = 1, Supplier = 2, Advisor = 3, Other = 4
| `clientType` | `short` |  | `clientProfile` | Personal = 1, Corporate = 2
| `supplierType` | `short` |  | `supplierProfile` | BillingAndServiceProvider = 1, BillingProvider = 2, ServiceProvider = 3
| `primaryPersonRecNo` | `long` |  | `profile` | 
| `primaryPersonName` | `string` | 256 | `profile` | 
| `primaryPersonFirstName` | `string` | 64 | `profile` | 
| `primaryPersonLastName` | `string` | 64 | `profile` | 
| `primaryPersonEmail` | `string` | 256 | `profile` | 
| `primaryPersonPhone` | `string` | 256 | `profile` | 
| `clientAnniversaryDay` | `short` |  | `clientProfile` | 
| `clientAnniversaryMonth` | `short` |  | `clientProfile` | 
| `clientAnniversaryYear` | `short` |  | `clientProfile` | 
| `clientAnniversaryNote` | `string` | 256 | `clientProfile` | 
| `clientAdvisorProfileRecNo` | `long` |  | `clientProfile` | 
| `clientAdvisorName` | `string` | 256 | `clientProfile` | 
| `clientBranchRecNo` | `long` |  | `clientProfile` | 
| `clientBranchName` | `string` | 64 | `clientProfile` | 
| `remarks` | `string` | 256 | `profile` | 
| `activeStatus` | `short` |  | `profile` | Inactive = 0, Active = 1, Pending = 2
| `primaryEmail` | `string` | 256 | `profile` | 
| `primaryEmailPermitMarketing` | `bool` |  | `profile` | 
| `primaryPhone` | `string` | 256 | `profile` | 
| `primaryPhonePermitMarketing` | `bool` |  | `profile` | 
| `preferredSupplier` | `bool` |  | `supplierProfile` | 
| `supplierTravelCategoryFlags` | `int` |  | `supplierProfile` | Air = 1, Hotel = 2, Car = 4, Cruise = 8, Tour = 16, Rail = 32, Transfer = 64, Insurance = 128, ServiceFee = 256, Excursion = 512, Misc = 1024
| `street1` | `string` | 128 | `address` | 
| `street2` | `string` | 128 | `address` | 
| `city` | `string` | 64 | `address` | 
| `stateProvince` | `string` | 32 | `address` | 
| `zipPostalCode` | `string` | 16 | `address` | 
| `country` | `string` | 4 | `address` | 
| `mailingStreet1` | `string` | 128 | `address` | 
| `mailingStreet2` | `string` | 128 | `address` | 
| `mailingCity` | `string` | 64 | `address` | 
| `mailingStateProvince` | `string` | 32 | `address` | 
| `mailingZipPostalCode` | `string` | 16 | `address` | 
| `mailingCountry` | `string` | 4 | `address` | 
| `addressPermitMarketing` | `bool` |  | `address` | 
| `supplierVendorId` | `string` | 10 | `supplierProfile` | 
| `supplierCommissionRate` | `short` |  | `supplierProfile` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `clientInformalSalutation` | `string` | 128 | `clientProfile` | 
| `clientFormalSalutation` | `string` | 128 | `clientProfile` | 
| `firstId` | `string` | 32 | `profile` | 
| `profileCommType` | `short` |  | `communication` | Phone = 1, Email = 2, SocialMedia = 3, Web = 4
| `profileCommValue` | `string` | 256 | `communication` | 
| `profileCommIsBillingContact` | `bool` |  | `communication` | ProfileSearch.profileCommIsBillingContact is deprecated, use profileCommContactOption instead.
| `profileCommContactOption` | `short` |  | `communication` | Billing = 1, CustomerService = 2
| `actionRecNo` | `long` |  | `clientProfileActionItem` | 
| `actionItemTriggerIndex` | `short` |  | `clientProfileActionItem` | FixedDate = 1, CreateDate = 2, AnniversaryDate = 3
| `actionItemDate` | `Date` |  | `clientProfileActionItem` | 
| `actionItemTriggerFixedDate` | `Date` |  | `clientProfileActionItem` | 
| `actionItemDescription` | `string` |  | `clientProfileActionItem` | 
| `actionItemCompleted` | `DateTimeOffset` |  | `clientProfileActionItem` | 
| `actionItemAssignedToAppUserRecNo` | `long` |  | `clientProfileActionItem` | 
| `actionItemAssignedToAppUserId` | `string` | 64 | `clientProfileActionItem` | 
| `imageCount` | `short` |  | `profile` | 
| `supplierAirlineNo` | `short` |  | `supplierProfile` | 
| `documentAcknowledgementRecNo` | `long` |  | `documentAcknowledgement` | 
| `documentAcknowledgementStatus` | `short` |  | `documentAcknowledgement` | Pending = 1, Acknowledged = 2, Expired = 3
| `documentAcknowledgementCreateDateTime` | `DateTimeOffset` |  | `documentAcknowledgement` | 
| `cardRecNo` | `long` |  | `card` | 
| `cardType` | `short` |  | `card` | CreditDebit = 1, Loyalty = 2, TravelDocument = 3
| `cardSubType` | `short` |  | `card` | 
| `cardNumber` | `string` | 64 | `card` | 
| `cardExpDate` | `Date` |  | `card` | 
| `cardDescription` | `string` | 512 | `card` | 
| `nameOnCard` | `string` | 64 | `card` | 
| `personRecNo` | `long` |  | `profile` | 
| `Person_recNo` | `long` |  | `profile` | 
| `Person_tagRecNo` | `long` |  | `profile` | 
| `Person_tagName` | `string` | 64 | `profile` | 
| `Person_tagValue` | `string` | 1024 | `profile` | 
| `Person_tags` | `string` |  | `profile` | 
| `Person_createDateTime` | `DateTimeOffset` |  | `profile` | 
| `Person_lastModifiedDateTime` | `DateTimeOffset` |  | `profile` | 
| `Person_name` | `string` | 256 | `profile` | 
| `Person_uniqueId` | `string` | 64 | `profile` | 
| `Person_firstName` | `string` | 64 | `profile` | 
| `Person_middleName` | `string` | 64 | `profile` | 
| `Person_lastName` | `string` | 64 | `profile` | 
| `Person_primaryPhone` | `string` | 256 | `profile` | 
| `Person_primaryPhoneMarketingPermission` | `bool` |  | `profile` | 
| `Person_primaryEmail` | `string` | 256 | `profile` | 
| `Person_primaryEmailMarketingPermission` | `bool` |  | `profile` | 
| `Person_birthdayDay` | `short` |  | `profile` | 
| `Person_birthdayMonth` | `short` |  | `profile` | 
| `Person_birthdayYear` | `short` |  | `profile` | 
| `Person_birthdayNote` | `string` | 256 | `profile` | 
| `Person_remarks` | `string` | 256 | `profile` | 
| `Person_cardType` | `short` |  | `profile` | CreditDebit = 1, Loyalty = 2, TravelDocument = 3
| `Person_cardSubType` | `short` |  | `profile` | 
| `Person_cardNumber` | `string` | 64 | `card` | 
| `Person_cardExpDate` | `Date` |  | `card` | 
| `Person_cardDescription` | `string` | 512 | `card` | 
| `Person_cardRecNo` | `long` |  | `card` | 
| `Person_nameOnCard` | `string` | 64 | `card` | 
| `Person_branchRecNo` | `long` |  | `profile` | 
| `Person_branchRecName` | `string` | 64 | `profile` | 
| `Person_advisorProfileRecNo` | `long` |  | `profile` | 
| `Person_advisorProfileName` | `string` | 256 | `profile` | 
| `Person_activeStatus` | `short` |  | `profile` | Inactive = 0, Active = 1, Pending = 2
| `Person_actionRecNo` | `long` |  | `profile` | 
| `Person_actionItemTriggerIndex` | `short` |  | `profile` | FixedDate = 1, CreateDate = 2, Birthday = 3
| `Person_actionItemDate` | `Date` |  | `profile` | 
| `Person_actionItemTriggerFixedDate` | `Date` |  | `profile` | 
| `Person_actionItemDescription` | `string` |  | `profile` | 
| `Person_actionItemCompleted` | `DateTimeOffset` |  | `profile` | 
| `Person_actionItemAssignedToAppUserRecNo` | `long` |  | `profile` | 
| `Person_actionItemAssignedToAppUserId` | `string` | 64 | `profile` | 
| `Person_associatedProfileNames` | `string` |  | `profile` | 
| `Person_associatedProfileRecNo` | `long` |  | `profilePersonLink` | 
| `Trip_recNo` | `long` |  | `profile` | 
| `Trip_tagRecNo` | `long` |  | `profile` | 
| `Trip_tagName` | `string` | 64 | `profile` | 
| `Trip_tagValue` | `string` | 1024 | `profile` | 
| `Trip_tags` | `string` |  | `profile` | 
| `Trip_createDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_lastModifiedDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_name` | `string` | 256 | `profile` | 
| `Trip_startDateTime` | `DateTime` |  | `profile` | 
| `Trip_startDateTargetTravelDate` | `DateTime` |  | `profile` | 
| `Trip_endDateTime` | `DateTime` |  | `profile` | 
| `Trip_targetTravelDate` | `Date` |  | `profile` | 
| `Trip_clientProfileRecNo` | `long` |  | `profile` | 
| `Trip_clientProfileName` | `string` | 256 | `profile` | 
| `Trip_clientProfileInfoName` | `string` | 256 | `profile` | 
| `Trip_advisorProfileRecNo` | `long` |  | `profile` | 
| `Trip_advisorProfileName` | `string` | 256 | `profile` | 
| `Trip_advisorProfileId` | `string` | 32 | `profile` | 
| `Trip_remarks` | `string` | 256 | `profile` | TripSearch.Remarks column deprecated
| `Trip_advisorRemarks` | `string` | 256 | `profile` | TripSearch.AdvisorRemarks column deprecated
| `Trip_cancelled` | `bool` |  | `profile` | 
| `Trip_destinations` | `string` |  | `profile` | 
| `Trip_destinationRecNo` | `long` |  | `profile` | 
| `Trip_destinationName` | `string` | 64 | `profile` | 
| `Trip_destinationRegionRecNo` | `long` |  | `profile` | 
| `Trip_destinationRegionName` | `string` | 64 | `profile` | 
| `Trip_branchRecNo` | `long` |  | `profile` | 
| `Trip_branchName` | `string` | 64 | `profile` | 
| `Trip_tripRecordLocator` | `string` | 32 | `profile` | 
| `Trip_visibility` | `short` |  | `profile` | 
| `Trip_tripTotalFare` | `long` |  | `profile` | 
| `Trip_tripCommissionAmount` | `long` |  | `profile` | 
| `Trip_tripClientBalance` | `long` |  | `profile` | 
| `Trip_tripInternalRemarks` | `string` |  | `profile` | 
| `Trip_reservationRecNo` | `long` |  | `profile` | 
| `Trip_reservationTagRecNo` | `long` |  | `profile` | 
| `Trip_reservationTagName` | `string` | 64 | `profile` | 
| `Trip_reservationTagValue` | `string` | 1024 | `profile` | 
| `Trip_reservationTags` | `string` |  | `profile` | 
| `Trip_reservationSupplierProfileRecNo` | `long` |  | `profile` | 
| `Trip_reservationSupplierProfileName` | `string` | 256 | `profile` | 
| `Trip_reservationSupplierProfileInfoName` | `string` | 256 | `profile` | 
| `Trip_reservationCommisionTriggerIndex` | `short` |  | `profile` | BookingDate = 1, DepartDate = 2, ReturnDate = 3, FinalPayDate = 4
| `Trip_reservationCommisionTriggerDaysOffset` | `short` |  | `profile` | 
| `Trip_reservationClientBalance` | `long` |  | `profile` | 
| `Trip_reservationSupplierBalance` | `long` |  | `profile` | 
| `Trip_reservationTrackClientPayments` | `bool` |  | `profile` | 
| `Trip_reservationStatus` | `short` |  | `profile` | Pending = 1, Confirmed = 2, Cancelled = 3, Voided = 4
| `Trip_reservationTravelCategoryRecNo` | `short` |  | `profile` | Air = 1, Hotel = 2, Car = 3, Cruise = 4, Tour = 5, Rail = 6, Transfer = 7, Insurance = 8, ServiceFee = 9, Excursion = 10, ClientVoucher = 11, GiftCertificate = 12, SupplierVoucher = 13, Misc = 99
| `Trip_reservationTravelCategoryName` | `string` | 32 | `profile` | 
| `Trip_reservationTravelSubCategoryRecNo` | `long` |  | `profile` | 
| `Trip_reservationTravelSubCategoryName` | `string` | 64 | `profile` | 
| `Trip_reservationTotalFare` | `long` |  | `profile` | 
| `Trip_reservationCommissionAmount` | `long` |  | `profile` | 
| `Trip_reservationCommissionRate` | `short` |  | `profile` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationBaseFare` | `long` |  | `profile` | 
| `Trip_reservationTaxAmount` | `long` |  | `profile` | 
| `Trip_reservationHighFare` | `long` |  | `profile` | 
| `Trip_reservationLowFare` | `long` |  | `profile` | 
| `Trip_reservationBookDateTime` | `DateTime` |  | `profile` | 
| `Trip_reservationStartDateTime` | `DateTime` |  | `profile` | 
| `Trip_reservationEndDateTime` | `DateTime` |  | `profile` | 
| `Trip_reservationConfirmationNo` | `string` | 64 | `profile` | 
| `Trip_reservationGroupBookingNumber` | `string` | 16 | `profile` | 
| `Trip_reservationRecordLocator` | `string` | 32 | `profile` | 
| `Trip_reservationDepositRecNo` | `long` |  | `profile` | 
| `Trip_reservationDepositDueDate` | `Date` |  | `profile` | Since reservations can now have multiple deposits, column will reflect earliest deposit that meets specified criteria
| `Trip_reservationDepositDueAmount` | `long` |  | `profile` | Since reservations can now have multiple deposits, column will reflect earliest deposit that meets specified criteria
| `Trip_reservationDepositCompleted` | `DateTimeOffset` |  | `profile` | 
| `Trip_reservationFinalPayDueDate` | `Date` |  | `profile` | 
| `Trip_reservationARCBSPNumber` | `int` |  | `profile` | 
| `Trip_reservationProviderProfileRecNo` | `long` |  | `profile` | 
| `Trip_reservationProviderProfileName` | `string` | 256 | `profile` | 
| `Trip_reservationProviderProfileInfoName` | `string` | 256 | `profile` | 
| `Trip_reservationTicketNo` | `long` |  | `profile` | 
| `Trip_reservationEndingTicketNo` | `long` |  | `profile` | 
| `Trip_reservationConfirmationNumber` | `string` | 64 | `profile` | TripSearch.ReservationConfirmationNumber column deprecated; use TripSearch.ReservationConfirmationNo instead
| `Trip_reservationConfirmationTicketNo` | `string` | 64 | `profile` | 
| `Trip_reservationConfirmedDateTime` | `DateTime` |  | `profile` | 
| `Trip_reservationPromoId` | `string` | 256 | `profile` | 
| `Trip_reservationSource` | `string` | 32 | `profile` | 
| `Trip_reservationPrimaryTravelerRecNo` | `long` |  | `profile` | 
| `Trip_reservationPrimaryTravelerName` | `string` | 256 | `profile` | 
| `Trip_reservationTravelerName` | `string` |  | `profile` | 
| `Trip_reservationTicketType` | `short` |  | `profile` | Normal = 1, ExchangeAddCollect = 2, ExchangeRefund = 3, CreditMemo = 4, DebitMemo = 5, TAAD = 6
| `Trip_reservationOriginalTicketNo` | `long` |  | `profile` | 
| `Trip_reservationCommissionDatePayable` | `Date` |  | `profile` | 
| `Trip_reservationCreateDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_reservationLastModifiedDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_reservationMarkupDiscount` | `long` |  | `profile` | 
| `Trip_reservationItineraryRemarks` | `string` |  | `profile` | ReservationItineraryRemarks column is being deprecated. Use ReservationRemarks instead.
| `Trip_reservationRemarks` | `string` |  | `profile` | 
| `Trip_reservationForeignCurrencyCode` | `string` | 3 | `profile` | 
| `Trip_reservationForeignTotalFare` | `long` |  | `profile` | 
| `Trip_reservationForeignCommissionAmount` | `long` |  | `profile` | 
| `Trip_reservationForeignConversionRate` | `int` |  | `profile` | Percentage values have an implied 4 digits after the decimal point. A value of 0.2512 == 25.12% is represented as 251200
| `Trip_reservationGstVatOnCommissionAmount` | `long` |  | `profile` | 
| `Trip_reservationGstVatOnCommissionOverride` | `bool` |  | `profile` | 
| `Trip_reservationGstVatOnCommissionRate` | `int` |  | `profile` | Percentage values have an implied 4 digits after the decimal point. A value of 0.2512 == 25.12% is represented as 251200
| `Trip_reservationTotalGstVatTaxAmount` | `long` |  | `profile` | 
| `Trip_reservationUnitDescription` | `string` |  | `profile` | 
| `Trip_reservationNumberOfUnits` | `short` |  | `profile` | 
| `Trip_tripActionRecNo` | `long` |  | `profile` | 
| `Trip_tripActionItemTriggerIndex` | `short` |  | `profile` | FixedDate = 1, StartDate = 2, EndDate = 3, TargetTravelDate = 4, CreateDate = 5, EarliestBookingDate = 6, EarliestDepositDate = 7, EarliestFinalPayDate = 8
| `Trip_tripActionItemDate` | `Date` |  | `profile` | 
| `Trip_tripActionItemTriggerFixedDate` | `Date` |  | `profile` | 
| `Trip_tripActionItemDescription` | `string` |  | `profile` | 
| `Trip_tripActionItemCompleted` | `DateTimeOffset` |  | `profile` | 
| `Trip_tripActionItemAssignedToAppUserRecNo` | `long` |  | `profile` | 
| `Trip_tripActionItemAssignedToAppUserId` | `string` | 64 | `profile` | 
| `Trip_reservationAdvisorRecNo` | `long` |  | `profile` | 
| `Trip_reservationAdvisorProfileRecNo` | `long` |  | `profile` | 
| `Trip_reservationAdvisorProfileName` | `string` | 256 | `profile` | 
| `Trip_reservationAdvisorProfileId` | `string` | 32 | `profile` | 
| `Trip_reservationAdvisorCommissionAmount` | `long` |  | `profile` | 
| `Trip_reservationAdvisorCommissionRate` | `short` |  | `profile` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationAdvisorReconciliationRecNo` | `long` |  | `profile` | 
| `Trip_reservationAdvisorReconciliationDate` | `Date` |  | `profile` | 
| `Trip_reservationAdvisorDefaultCommissionRate` | `short` |  | `profile` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationAdvisorDefaultCommissionAmount` | `long` |  | `profile` | 
| `Trip_reservationAccountingEntryRecNo` | `long` |  | `profile` | 
| `Trip_reservationAccountingEntryCreateDate` | `Date` |  | `profile` | 
| `Trip_reservationTravelerRecNo` | `long` |  | `profile` | 
| `Trip_reservationAdvisorsDatePayable` | `Date` |  | `profile` | 
| `Trip_tripPaymentAuthorizationRecNo` | `long` |  | `profile` | 
| `Trip_tripPaymentAuthorizationStatus` | `short` |  | `profile` | Pending = 1, Authorized = 2, Expired = 3
| `Trip_tripPaymentAuthorizationCreateDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_tripPaymentAuthorizationExpirationDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_reservationSupplierPaymentTotal` | `long` |  | `profile` | 
| `Trip_reservationClientPaymentTotal` | `long` |  | `profile` | 
| `Trip_tripDocumentAcknowledgementRecNo` | `long` |  | `profile` | 
| `Trip_tripDocumentAcknowledgementStatus` | `short` |  | `profile` | Pending = 1, Acknowledged = 2, Expired = 3
| `Trip_tripDocumentAcknowledgementCreateDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_tripDocumentAcknowledgementAcknowledgeByDateTime` | `DateTimeOffset` |  | `profile` | 
| `Trip_tripDocumentAcknowledgementDocumentTemplateRecNo` | `long` |  | `profile` | 
| `Trip_tripWarningMessages` | `string` |  | `profile` | 
| `Trip_reservationWarningMessages` | `string` |  | `profile` | 
| `Trip_reservationFareSavings` | `long` |  | `profile` | 
| `Trip_reservationFareLoss` | `long` |  | `profile` | 
| `Trip_reservationAirItinerary` | `string` | 128 | `profile` | 
| `Trip_reservationAirIndicator` | `short` |  | `profile` | Domestic = 1, International = 2, Transborder = 3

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
| `profileType` | [`short<short>`] | `profileType` | Client = 1, Supplier = 2, Advisor = 3, Other = 4
| `profileName` | [`StringSearchParam`](StringSearchParam) | `name` | 
| `profileUniqueId` | `string` | `uniqueId` | 
| `commType` | [`short<short>`] | `profileCommType` | Phone = 1, Email = 2, SocialMedia = 3, Web = 4
| `commValue` | [`StringSearchParam`](StringSearchParam) | `profileCommValue` | 
| `commValueCountryDomain` | `string` |  | 
| `commValueCityArea` | `string` |  | 
| `commValueUserSpecific` | [`StringSearchParam`](StringSearchParam) |  | 
| `clientAnniversaryMonth` | [`NumSearchParam`](NumSearchParam) | `clientAnniversaryMonth` | 
| `clientAnniversaryMonthFrom` | `long` |  | 
| `clientAnniversaryMonthTo` | `long` |  | 
| `clientAnniversaryDayFrom` | `long` |  | 
| `clientAnniversaryDayTo` | `long` |  | 
| `clientAdvisorProfileRecNo` | [`NumSearchParam`](NumSearchParam) | `clientAdvisorProfileRecNo` | 
| `clientType` | [`short<short>`] | `clientType` | Personal = 1, Corporate = 2
| `supplierType` | `EnumSearchParam<SupplierType>` | `supplierType` | BillingAndServiceProvider = 1, BillingProvider = 2, ServiceProvider = 3
| `activeStatus` | [`short<short>`] | `activeStatus` | Inactive = 0, Active = 1, Pending = 2
| `clientBranchRecNo` | [`NumSearchParam`](NumSearchParam) | `clientBranchRecNo` | 
| `personRecNo` | [`NumSearchParam`](NumSearchParam) |  | 
| `personFirstName` | [`StringSearchParam`](StringSearchParam) |  | Parameter personFirstName is deprecated, use personSearchParams.firstName instead.
| `personLastName` | [`StringSearchParam`](StringSearchParam) |  | Parameter personLastName is deprecated, use personSearchParams.lastName instead.
| `preferredSupplier` | `bool` | `preferredSupplier` | 
| `street1` | [`StringSearchParam`](StringSearchParam) | `street1` | 
| `city` | [`StringSearchParam`](StringSearchParam) | `city` | 
| `stateProvince` | [`StringSearchParam`](StringSearchParam) | `stateProvince` | 
| `zipPostalCode` | [`StringSearchParam`](StringSearchParam) | `zipPostalCode` | 
| `country` | [`StringSearchParam`](StringSearchParam) | `country` | 
| `marketing` | [`MarketingSearchParam[]`](MarketingSearchParam) |  | 
| `id` | [`StringSearchParam`](StringSearchParam) |  | 
| `emailPermitMarketing` | `bool` |  | 
| `phonePermitMarketing` | `bool` |  | 
| `addressPermitMarketing` | `bool` | `addressPermitMarketing` | 
| `supplierVendorId` | [`StringSearchParam`](StringSearchParam) | `supplierVendorId` | 
| `supplierTravelCategoryFlags` | [`int<int>`] | `supplierTravelCategoryFlags` | Air = 1, Hotel = 2, Car = 4, Cruise = 8, Tour = 16, Rail = 32, Transfer = 64, Insurance = 128, ServiceFee = 256, Excursion = 512, Misc = 1024
| `profileCommunicationBillingContact` | `bool` | `profileCommIsBillingContact` | 
| `clientActionItemCompleted` | `bool` | `actionItemCompleted` | 
| `clientActionItemDateFrom` | `DateSearchParam` | `actionItemDate` | 
| `clientActionItemDateTo` | `DateSearchParam` | `actionItemDate` | 
| `clientActionItemAssignedToAppUserRecNo` | [`NumSearchParam`](NumSearchParam) | `actionItemAssignedToAppUserRecNo` | 
| `supplierAirlineNo` | [`NumSearchParam`](NumSearchParam) | `supplierAirlineNo` | 
| `clientDocumentAcknowledgementRecNo` | [`NumSearchParam`](NumSearchParam) | `documentAcknowledgementRecNo` | 
| `clientDocumentAcknowledgementStatus` | `EnumSearchParam<Status>` | `documentAcknowledgementStatus` | Pending = 1, Acknowledged = 2, Expired = 3
| `clientDocumentAcknowledgementCreateDateTimeFrom` | `DateTimeUTCSearchParam` | `documentAcknowledgementCreateDateTime` | 
| `clientDocumentAcknowledgementCreateDateTimeTo` | `DateTimeUTCSearchParam` | `documentAcknowledgementCreateDateTime` | 
| `clientTripSearchParams` | `TripSearchParams` |  | 
| `supplierTripSearchParams` | `TripSearchParams` |  | 
| `clientActivitySearchParams` | `ActivitySearchParams` |  | 
| `personSearchParams` | `PersonSearchParams` |  | 

| Status code | Description |
| ----------- | ----------- |
| 200 | Ok |
| 401 | Unauthorized |
| 403 | Forbidden |

#### Example request: a profile search that returns the profile recNo and name for active client profiles whose name starts with "Able"
```sh
POST https://api-dev.trestechnologies.com/profileSearch
Content-Type: application/json
Authorization: Bearer <session-token>
{
  "profileType": 1,
  "activeStatus": true,
  "profileName": {
    "value": [
      "Able"
    ],
    "compareCondition": 5
  },
  "includeCols": [
    "recNo",
    "name"
  ]
}
```

#### Example response
```sh
Content-Type: application/json
Status: 200 Ok
[
  {
    "recNo": 1519190,
    "name": "Able Family"
  },
  {
    "recNo": 1518989,
    "name": "Able/Ken"
  },
  {
    "recNo": 2089967,
    "name": "Abler/Hale Nicole"
  },
  {
    "recNo": 1517502,
    "name": "Abler/Ken"
  }
]
```

