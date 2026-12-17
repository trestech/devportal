---
layout: api_page
title: "PersonSearch"
description: "PersonSearch returns data for persons (travelers)"
assembly_version: "1.8.6.6"
---

PersonSearch returns data for persons (travelers).

User needs at least select permission for person records. Results may be filtered if person permission includes OnlySelf (based on user's linked advisors) or if permission includes OnlyBranch (based on user's branch).

See: [Person](Person.html)

Permission Areas: Person

| Column | Type | Size | Table | Description |
| ------ | ---- | ---- | ----- | ----------- |
| `recNo` | `long` |  | `person` | 
| `tagRecNo` | `long` |  | `person` | 
| `tagName` | `string` | 64 | `person` | 
| `tagValue` | `string` | 1024 | `person` | 
| `tags` | `string` |  | `person` | 
| `summaryCount` | `int` |  | `person` | 
| `createDateTime` | `DateTimeOffset` |  | `person` | 
| `lastModifiedDateTime` | `DateTimeOffset` |  | `person` | 
| `name` | `string` | 256 | `person` | 
| `uniqueId` | `string` | 64 | `person` | 
| `firstName` | `string` | 64 | `person` | 
| `middleName` | `string` | 64 | `person` | 
| `lastName` | `string` | 64 | `person` | 
| `primaryPhone` | `string` | 256 | `person` | 
| `primaryPhoneMarketingPermission` | `bool` |  | `person` | 
| `primaryEmail` | `string` | 256 | `person` | 
| `primaryEmailMarketingPermission` | `bool` |  | `person` | 
| `birthdayDay` | `short` |  | `person` | 
| `birthdayMonth` | `short` |  | `person` | 
| `birthdayYear` | `short` |  | `person` | 
| `birthdayNote` | `string` | 256 | `person` | 
| `remarks` | `string` | 256 | `person` | 
| `cardType` | `short` |  | `person` | CreditDebit = 1, Loyalty = 2, TravelDocument = 3
| `cardSubType` | `short` |  | `person` | 
| `cardNumber` | `string` | 64 | `card` | 
| `cardExpDate` | `Date` |  | `card` | 
| `cardDescription` | `string` | 512 | `card` | 
| `cardRecNo` | `long` |  | `card` | 
| `nameOnCard` | `string` | 64 | `card` | 
| `branchRecNo` | `long` |  | `person` | 
| `branchRecName` | `string` | 64 | `person` | 
| `advisorProfileRecNo` | `long` |  | `person` | 
| `advisorProfileName` | `string` | 256 | `person` | 
| `activeStatus` | `short` |  | `person` | Inactive = 0, Active = 1, Pending = 2
| `actionRecNo` | `long` |  | `personActionItem` | 
| `actionItemTriggerIndex` | `short` |  | `personActionItem` | FixedDate = 1, CreateDate = 2, Birthday = 3
| `actionItemDate` | `Date` |  | `personActionItem` | 
| `actionItemTriggerFixedDate` | `Date` |  | `personActionItem` | 
| `actionItemDescription` | `string` |  | `personActionItem` | 
| `actionItemCompleted` | `DateTimeOffset` |  | `personActionItem` | 
| `actionItemAssignedToAppUserRecNo` | `long` |  | `personActionItem` | 
| `actionItemAssignedToAppUserId` | `string` | 64 | `personActionItem` | 
| `associatedProfileNames` | `string` |  | `person` | 
| `associatedProfileRecNo` | `long` |  | `profilePersonLink` | 
| `Profile_recNo` | `long` |  | `person` | 
| `Profile_tagRecNo` | `long` |  | `person` | 
| `Profile_tagName` | `string` | 64 | `person` | 
| `Profile_tagValue` | `string` | 1024 | `person` | 
| `Profile_tags` | `string` |  | `person` | 
| `Profile_createDateTime` | `DateTimeOffset` |  | `person` | 
| `Profile_lastModifiedDateTime` | `DateTimeOffset` |  | `person` | 
| `Profile_name` | `string` | 256 | `person` | 
| `Profile_uniqueId` | `string` | 64 | `person` | 
| `Profile_profileType` | `short` |  | `person` | Client = 1, Supplier = 2, Advisor = 3, Other = 4
| `Profile_clientType` | `short` |  | `clientProfile` | Personal = 1, Corporate = 2
| `Profile_supplierType` | `short` |  | `supplierProfile` | BillingAndServiceProvider = 1, BillingProvider = 2, ServiceProvider = 3
| `Profile_primaryPersonRecNo` | `long` |  | `person` | 
| `Profile_primaryPersonName` | `string` | 256 | `person` | 
| `Profile_primaryPersonFirstName` | `string` | 64 | `person` | 
| `Profile_primaryPersonLastName` | `string` | 64 | `person` | 
| `Profile_primaryPersonEmail` | `string` | 256 | `person` | 
| `Profile_primaryPersonPhone` | `string` | 256 | `person` | 
| `Profile_clientAnniversaryDay` | `short` |  | `clientProfile` | 
| `Profile_clientAnniversaryMonth` | `short` |  | `clientProfile` | 
| `Profile_clientAnniversaryYear` | `short` |  | `clientProfile` | 
| `Profile_clientAnniversaryNote` | `string` | 256 | `clientProfile` | 
| `Profile_clientAdvisorProfileRecNo` | `long` |  | `clientProfile` | 
| `Profile_clientAdvisorName` | `string` | 256 | `clientProfile` | 
| `Profile_clientBranchRecNo` | `long` |  | `clientProfile` | 
| `Profile_clientBranchName` | `string` | 64 | `clientProfile` | 
| `Profile_remarks` | `string` | 256 | `person` | 
| `Profile_activeStatus` | `short` |  | `person` | Inactive = 0, Active = 1, Pending = 2
| `Profile_primaryEmail` | `string` | 256 | `person` | 
| `Profile_primaryEmailPermitMarketing` | `bool` |  | `person` | 
| `Profile_primaryPhone` | `string` | 256 | `person` | 
| `Profile_primaryPhonePermitMarketing` | `bool` |  | `person` | 
| `Profile_preferredSupplier` | `bool` |  | `supplierProfile` | 
| `Profile_supplierTravelCategoryFlags` | `int` |  | `supplierProfile` | Air = 1, Hotel = 2, Car = 4, Cruise = 8, Tour = 16, Rail = 32, Transfer = 64, Insurance = 128, ServiceFee = 256, Excursion = 512, Misc = 1024
| `Profile_street1` | `string` | 128 | `address` | 
| `Profile_street2` | `string` | 128 | `address` | 
| `Profile_city` | `string` | 64 | `address` | 
| `Profile_stateProvince` | `string` | 32 | `address` | 
| `Profile_zipPostalCode` | `string` | 16 | `address` | 
| `Profile_country` | `string` | 4 | `address` | 
| `Profile_mailingStreet1` | `string` | 128 | `address` | 
| `Profile_mailingStreet2` | `string` | 128 | `address` | 
| `Profile_mailingCity` | `string` | 64 | `address` | 
| `Profile_mailingStateProvince` | `string` | 32 | `address` | 
| `Profile_mailingZipPostalCode` | `string` | 16 | `address` | 
| `Profile_mailingCountry` | `string` | 4 | `address` | 
| `Profile_addressPermitMarketing` | `bool` |  | `address` | 
| `Profile_supplierVendorId` | `string` | 10 | `supplierProfile` | 
| `Profile_supplierCommissionRate` | `short` |  | `supplierProfile` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Profile_clientInformalSalutation` | `string` | 128 | `clientProfile` | 
| `Profile_clientFormalSalutation` | `string` | 128 | `clientProfile` | 
| `Profile_firstId` | `string` | 32 | `person` | 
| `Profile_profileCommType` | `short` |  | `communication` | Phone = 1, Email = 2, SocialMedia = 3, Web = 4
| `Profile_profileCommValue` | `string` | 256 | `communication` | 
| `Profile_profileCommIsBillingContact` | `bool` |  | `communication` | ProfileSearch.profileCommIsBillingContact is deprecated, use profileCommContactOption instead.
| `Profile_profileCommContactOption` | `short` |  | `communication` | Billing = 1, CustomerService = 2
| `Profile_actionRecNo` | `long` |  | `person` | 
| `Profile_actionItemTriggerIndex` | `short` |  | `person` | FixedDate = 1, CreateDate = 2, AnniversaryDate = 3
| `Profile_actionItemDate` | `Date` |  | `person` | 
| `Profile_actionItemTriggerFixedDate` | `Date` |  | `person` | 
| `Profile_actionItemDescription` | `string` |  | `person` | 
| `Profile_actionItemCompleted` | `DateTimeOffset` |  | `person` | 
| `Profile_actionItemAssignedToAppUserRecNo` | `long` |  | `person` | 
| `Profile_actionItemAssignedToAppUserId` | `string` | 64 | `person` | 
| `Profile_imageCount` | `short` |  | `person` | 
| `Profile_supplierAirlineNo` | `short` |  | `supplierProfile` | 
| `Profile_documentAcknowledgementRecNo` | `long` |  | `person` | 
| `Profile_documentAcknowledgementStatus` | `short` |  | `person` | Pending = 1, Acknowledged = 2, Expired = 3
| `Profile_documentAcknowledgementCreateDateTime` | `DateTimeOffset` |  | `person` | 
| `Profile_cardRecNo` | `long` |  | `card` | 
| `Profile_cardType` | `short` |  | `card` | CreditDebit = 1, Loyalty = 2, TravelDocument = 3
| `Profile_cardSubType` | `short` |  | `card` | 
| `Profile_cardNumber` | `string` | 64 | `card` | 
| `Profile_cardExpDate` | `Date` |  | `card` | 
| `Profile_cardDescription` | `string` | 512 | `card` | 
| `Profile_nameOnCard` | `string` | 64 | `card` | 
| `Profile_personRecNo` | `long` |  | `person` | 
| `Trip_recNo` | `long` |  | `person` | 
| `Trip_tagRecNo` | `long` |  | `person` | 
| `Trip_tagName` | `string` | 64 | `person` | 
| `Trip_tagValue` | `string` | 1024 | `person` | 
| `Trip_tags` | `string` |  | `person` | 
| `Trip_createDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_lastModifiedDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_name` | `string` | 256 | `person` | 
| `Trip_startDateTime` | `DateTime` |  | `person` | 
| `Trip_startDateTargetTravelDate` | `DateTime` |  | `person` | 
| `Trip_endDateTime` | `DateTime` |  | `person` | 
| `Trip_targetTravelDate` | `Date` |  | `person` | 
| `Trip_clientProfileRecNo` | `long` |  | `person` | 
| `Trip_clientProfileName` | `string` | 256 | `person` | 
| `Trip_clientProfileInfoName` | `string` | 256 | `person` | 
| `Trip_advisorProfileRecNo` | `long` |  | `person` | 
| `Trip_advisorProfileName` | `string` | 256 | `person` | 
| `Trip_advisorProfileId` | `string` | 32 | `person` | 
| `Trip_remarks` | `string` | 256 | `person` | TripSearch.Remarks column deprecated
| `Trip_advisorRemarks` | `string` | 256 | `person` | TripSearch.AdvisorRemarks column deprecated
| `Trip_cancelled` | `bool` |  | `person` | 
| `Trip_destinations` | `string` |  | `person` | 
| `Trip_destinationRecNo` | `long` |  | `person` | 
| `Trip_destinationName` | `string` | 64 | `person` | 
| `Trip_destinationRegionRecNo` | `long` |  | `person` | 
| `Trip_destinationRegionName` | `string` | 64 | `person` | 
| `Trip_branchRecNo` | `long` |  | `person` | 
| `Trip_branchName` | `string` | 64 | `person` | 
| `Trip_tripRecordLocator` | `string` | 32 | `person` | 
| `Trip_visibility` | `short` |  | `person` | 
| `Trip_tripTotalFare` | `long` |  | `person` | 
| `Trip_tripCommissionAmount` | `long` |  | `person` | 
| `Trip_tripClientBalance` | `long` |  | `person` | 
| `Trip_tripInternalRemarks` | `string` |  | `person` | 
| `Trip_reservationRecNo` | `long` |  | `person` | 
| `Trip_reservationTagRecNo` | `long` |  | `person` | 
| `Trip_reservationTagName` | `string` | 64 | `person` | 
| `Trip_reservationTagValue` | `string` | 1024 | `person` | 
| `Trip_reservationTags` | `string` |  | `person` | 
| `Trip_reservationSupplierProfileRecNo` | `long` |  | `person` | 
| `Trip_reservationSupplierProfileName` | `string` | 256 | `person` | 
| `Trip_reservationSupplierProfileInfoName` | `string` | 256 | `person` | 
| `Trip_reservationCommisionTriggerIndex` | `short` |  | `person` | BookingDate = 1, DepartDate = 2, ReturnDate = 3, FinalPayDate = 4
| `Trip_reservationCommisionTriggerDaysOffset` | `short` |  | `person` | 
| `Trip_reservationClientBalance` | `long` |  | `person` | 
| `Trip_reservationSupplierBalance` | `long` |  | `person` | 
| `Trip_reservationTrackClientPayments` | `bool` |  | `person` | 
| `Trip_reservationStatus` | `short` |  | `person` | Pending = 1, Confirmed = 2, Cancelled = 3, Voided = 4
| `Trip_reservationTravelCategoryRecNo` | `short` |  | `person` | Air = 1, Hotel = 2, Car = 3, Cruise = 4, Tour = 5, Rail = 6, Transfer = 7, Insurance = 8, ServiceFee = 9, Excursion = 10, ClientVoucher = 11, GiftCertificate = 12, SupplierVoucher = 13, Misc = 99
| `Trip_reservationTravelCategoryName` | `string` | 32 | `person` | 
| `Trip_reservationTravelSubCategoryRecNo` | `long` |  | `person` | 
| `Trip_reservationTravelSubCategoryName` | `string` | 64 | `person` | 
| `Trip_reservationTotalFare` | `long` |  | `person` | 
| `Trip_reservationCommissionAmount` | `long` |  | `person` | 
| `Trip_reservationCommissionRate` | `short` |  | `person` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationBaseFare` | `long` |  | `person` | 
| `Trip_reservationTaxAmount` | `long` |  | `person` | 
| `Trip_reservationHighFare` | `long` |  | `person` | 
| `Trip_reservationLowFare` | `long` |  | `person` | 
| `Trip_reservationBookDateTime` | `DateTime` |  | `person` | 
| `Trip_reservationStartDateTime` | `DateTime` |  | `person` | 
| `Trip_reservationEndDateTime` | `DateTime` |  | `person` | 
| `Trip_reservationConfirmationNo` | `string` | 64 | `person` | 
| `Trip_reservationGroupBookingNumber` | `string` | 16 | `person` | 
| `Trip_reservationRecordLocator` | `string` | 32 | `person` | 
| `Trip_reservationDepositRecNo` | `long` |  | `person` | 
| `Trip_reservationDepositDueDate` | `Date` |  | `person` | Since reservations can now have multiple deposits, column will reflect earliest deposit that meets specified criteria
| `Trip_reservationDepositDueAmount` | `long` |  | `person` | Since reservations can now have multiple deposits, column will reflect earliest deposit that meets specified criteria
| `Trip_reservationDepositCompleted` | `DateTimeOffset` |  | `person` | 
| `Trip_reservationFinalPayDueDate` | `Date` |  | `person` | 
| `Trip_reservationARCBSPNumber` | `int` |  | `person` | 
| `Trip_reservationProviderProfileRecNo` | `long` |  | `person` | 
| `Trip_reservationProviderProfileName` | `string` | 256 | `person` | 
| `Trip_reservationProviderProfileInfoName` | `string` | 256 | `person` | 
| `Trip_reservationTicketNo` | `long` |  | `person` | 
| `Trip_reservationEndingTicketNo` | `long` |  | `person` | 
| `Trip_reservationConfirmationNumber` | `string` | 64 | `person` | TripSearch.ReservationConfirmationNumber column deprecated; use TripSearch.ReservationConfirmationNo instead
| `Trip_reservationConfirmationTicketNo` | `string` | 64 | `person` | 
| `Trip_reservationConfirmedDateTime` | `DateTime` |  | `person` | 
| `Trip_reservationPromoId` | `string` | 256 | `person` | 
| `Trip_reservationSource` | `string` | 32 | `person` | 
| `Trip_reservationPrimaryTravelerRecNo` | `long` |  | `person` | 
| `Trip_reservationPrimaryTravelerName` | `string` | 256 | `person` | 
| `Trip_reservationTravelerName` | `string` |  | `person` | 
| `Trip_reservationTicketType` | `short` |  | `person` | Normal = 1, ExchangeAddCollect = 2, ExchangeRefund = 3, CreditMemo = 4, DebitMemo = 5, TAAD = 6
| `Trip_reservationOriginalTicketNo` | `long` |  | `person` | 
| `Trip_reservationCommissionDatePayable` | `Date` |  | `person` | 
| `Trip_reservationCreateDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_reservationLastModifiedDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_reservationMarkupDiscount` | `long` |  | `person` | 
| `Trip_reservationItineraryRemarks` | `string` |  | `person` | ReservationItineraryRemarks column is being deprecated. Use ReservationRemarks instead.
| `Trip_reservationRemarks` | `string` |  | `person` | 
| `Trip_reservationForeignCurrencyCode` | `string` | 3 | `person` | 
| `Trip_reservationForeignTotalFare` | `long` |  | `person` | 
| `Trip_reservationForeignCommissionAmount` | `long` |  | `person` | 
| `Trip_reservationForeignConversionRate` | `int` |  | `person` | Percentage values have an implied 4 digits after the decimal point. A value of 0.2512 == 25.12% is represented as 251200
| `Trip_reservationGstVatOnCommissionAmount` | `long` |  | `person` | 
| `Trip_reservationGstVatOnCommissionOverride` | `bool` |  | `person` | 
| `Trip_reservationGstVatOnCommissionRate` | `int` |  | `person` | Percentage values have an implied 4 digits after the decimal point. A value of 0.2512 == 25.12% is represented as 251200
| `Trip_reservationTotalGstVatTaxAmount` | `long` |  | `person` | 
| `Trip_reservationUnitDescription` | `string` |  | `person` | 
| `Trip_reservationNumberOfUnits` | `short` |  | `person` | 
| `Trip_tripActionRecNo` | `long` |  | `person` | 
| `Trip_tripActionItemTriggerIndex` | `short` |  | `person` | FixedDate = 1, StartDate = 2, EndDate = 3, TargetTravelDate = 4, CreateDate = 5, EarliestBookingDate = 6, EarliestDepositDate = 7, EarliestFinalPayDate = 8
| `Trip_tripActionItemDate` | `Date` |  | `person` | 
| `Trip_tripActionItemTriggerFixedDate` | `Date` |  | `person` | 
| `Trip_tripActionItemDescription` | `string` |  | `person` | 
| `Trip_tripActionItemCompleted` | `DateTimeOffset` |  | `person` | 
| `Trip_tripActionItemAssignedToAppUserRecNo` | `long` |  | `person` | 
| `Trip_tripActionItemAssignedToAppUserId` | `string` | 64 | `person` | 
| `Trip_reservationAdvisorRecNo` | `long` |  | `person` | 
| `Trip_reservationAdvisorProfileRecNo` | `long` |  | `person` | 
| `Trip_reservationAdvisorProfileName` | `string` | 256 | `person` | 
| `Trip_reservationAdvisorProfileId` | `string` | 32 | `person` | 
| `Trip_reservationAdvisorCommissionAmount` | `long` |  | `person` | 
| `Trip_reservationAdvisorCommissionRate` | `short` |  | `person` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationAdvisorReconciliationRecNo` | `long` |  | `person` | 
| `Trip_reservationAdvisorReconciliationDate` | `Date` |  | `person` | 
| `Trip_reservationAdvisorDefaultCommissionRate` | `short` |  | `person` | Percentage values have an implied 2 digits after the decimal point. A value of 25% is represented as 2500
| `Trip_reservationAdvisorDefaultCommissionAmount` | `long` |  | `person` | 
| `Trip_reservationAccountingEntryRecNo` | `long` |  | `person` | 
| `Trip_reservationAccountingEntryCreateDate` | `Date` |  | `person` | 
| `Trip_reservationTravelerRecNo` | `long` |  | `person` | 
| `Trip_reservationAdvisorsDatePayable` | `Date` |  | `person` | 
| `Trip_tripPaymentAuthorizationRecNo` | `long` |  | `person` | 
| `Trip_tripPaymentAuthorizationStatus` | `short` |  | `person` | Pending = 1, Authorized = 2, Expired = 3
| `Trip_tripPaymentAuthorizationCreateDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_tripPaymentAuthorizationExpirationDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_reservationSupplierPaymentTotal` | `long` |  | `person` | 
| `Trip_reservationClientPaymentTotal` | `long` |  | `person` | 
| `Trip_tripDocumentAcknowledgementRecNo` | `long` |  | `person` | 
| `Trip_tripDocumentAcknowledgementStatus` | `short` |  | `person` | Pending = 1, Acknowledged = 2, Expired = 3
| `Trip_tripDocumentAcknowledgementCreateDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_tripDocumentAcknowledgementAcknowledgeByDateTime` | `DateTimeOffset` |  | `person` | 
| `Trip_tripDocumentAcknowledgementDocumentTemplateRecNo` | `long` |  | `person` | 
| `Trip_tripWarningMessages` | `string` |  | `person` | 
| `Trip_reservationWarningMessages` | `string` |  | `person` | 
| `Trip_reservationFareSavings` | `long` |  | `person` | 
| `Trip_reservationFareLoss` | `long` |  | `person` | 
| `Trip_reservationAirItinerary` | `string` | 128 | `person` | 
| `Trip_reservationAirIndicator` | `short` |  | `person` | Domestic = 1, International = 2, Transborder = 3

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
| `UniqueId` | `string` | `uniqueId` | 
| `firstName` | [`StringSearchParam`](StringSearchParam) | `firstName` | 
| `middleName` | [`StringSearchParam`](StringSearchParam) | `middleName` | 
| `lastName` | [`StringSearchParam`](StringSearchParam) | `lastName` | 
| `commType` | [`short<short>`] |  | Phone = 1, Email = 2, SocialMedia = 3, Web = 4
| `commValue` | [`StringSearchParam`](StringSearchParam) |  | 
| `commValueCountryDomain` | [`StringSearchParam`](StringSearchParam) |  | 
| `commValueCityArea` | [`StringSearchParam`](StringSearchParam) |  | 
| `commValueUserSpecific` | [`StringSearchParam`](StringSearchParam) |  | 
| `profileRecNo` | [`NumSearchParam`](NumSearchParam) | `profile_recNo` | 
| `birthdayMonth` | [`NumSearchParam`](NumSearchParam) | `birthdayMonth` | 
| `birthdayMonthFrom` | `long` |  | 
| `birthdayMonthTo` | `long` |  | 
| `birthdayDayFrom` | `long` |  | 
| `birthdayDayTo` | `long` |  | 
| `marketing` | [`MarketingSearchParam[]`](MarketingSearchParam) |  | 
| `emailPermitMarketing` | `bool` |  | 
| `phonePermitMarketing` | `bool` |  | 
| `cardType` | [`short<short>`] | `cardType` | CreditDebit = 1, Loyalty = 2, TravelDocument = 3
| `cardSubType` | [`NumSearchParam`](NumSearchParam) | `cardSubType` | 
| `cardExpirationDateFrom` | `DateSearchParam` | `cardExpDate` | 
| `cardExpirationDateTo` | `DateSearchParam` | `cardExpDate` | 
| `AdvisorProfileRecNo` | [`NumSearchParam`](NumSearchParam) | `advisorProfileRecNo` | 
| `activeStatus` | [`short<short>`] | `activeStatus` | Inactive = 0, Active = 1, Pending = 2
| `actionItemCompleted` | `bool` | `actionItemCompleted` | 
| `actionItemDateFrom` | `DateSearchParam` | `actionItemDate` | 
| `actionItemDateTo` | `DateSearchParam` | `actionItemDate` | 
| `actionItemAssignedToAppUserRecNo` | [`NumSearchParam`](NumSearchParam) | `actionItemAssignedToAppUserRecNo` | 
| `personTripSearchParams` | `TripSearchParams` |  | 
| `personActivitySearchParams` | `ActivitySearchParams` |  | 
| `personProfileSearchParams` | `ProfileSearchParams` |  | 

| Status code | Description |
| ----------- | ----------- |
| 200 | Ok |
| 401 | Unauthorized |
| 403 | Forbidden |

#### Example request: a person search that returns the recNo and name for persons whose last name starts with "Able"
```sh
POST https://api-dev.trestechnologies.com/personSearch
Content-Type: application/json
Authorization: Bearer <session-token>
{
  "lastName": {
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
    "recNo": 1969998,
    "name": "Abler/Sue"
  },
  {
    "recNo": 1969999,
    "name": "Abler/Ken"
  },
  {
    "recNo": 1970000,
    "name": "Abler/Hale Nicole"
  }
]
```

