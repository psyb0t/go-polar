# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.7.0, 2027-01-01

- Breaking: the spec version is now 2027-01. `CheckoutLinkCreate` and its `CheckoutLinkCreateProduct`, `CheckoutLinkCreateProductPrice` and `CheckoutLinkCreateProducts` variants are removed, along with their `As`, `From`, `Merge` and `UnmarshalJSON` helpers.
- Breaking: `CheckoutsCreateJSONRequestBody` is now `CheckoutCreate` instead of `CheckoutProductsCreate`, and `CheckoutsClientConfirmJSONRequestBody` is now `CheckoutConfirm` instead of `CheckoutConfirmStripe`. `CheckoutPriceCreate` and `CheckoutProductCreate` are removed.
- Breaking: `LegacyRecurringProductPrice`, its variants and the `As`, `From` and `Merge` helpers on the `*_Prices_Item` types are removed. `LegacyOrganizationStatus` is removed.
- Breaking: `ProductPriceId` is removed from `Checkout`, `CheckoutPublic`, `CheckoutPublicConfirmed`, `CheckoutConfirmStripe`, `CheckoutUpdate` and `CheckoutUpdatePublic`. `CustomerOrganizationFeatureSettings.MemberModelEnabled` is removed.
- Breaking: `Amount` and `Currency` are removed from the fixed discount types and from `DiscountUpdate`. `DiscountFixedCreate.Amounts` is now `map[string]int`, not a pointer.
- Breaking: `Name` and `Slug` on `AuthorizeOrganization`, `BenefitSubscriberOrganization`, `CheckoutOrganization` and `CustomerOrganization` are now `*string`. `CreditedUnits` on the customer meter types is now `float64`. `StartedAt` on `CustomerSubscription`, `CustomerStateSubscription` and `CustomerOrderSubscription` is now `time.Time`.
- Breaking: `CustomerPortalOrdersGetResponse.JSON200` now has the type `*CustomerPortalOrdersGet200JSONResponse`, not `*CustomerOrder`.
- Added client methods, with `WithResponse` variants, for benefit grants (`BenefitGrantsCreate`, `BenefitGrantsUpdate`, `BenefitGrantsRevoke`), `BenefitsGetExternal`, `MetersGetExternal`, `ProductsGetExternal`, `OrganizationsGetExternal` and `OrganizationsUpdateExternal`.
- Added client methods for `CustomerMetersCredits`, `CustomerMetersReverseCredit`, `CustomerPortalOrdersCreate`, `CustomerPortalOrdersPay`, `OrganizationDomains*`, `OrganizationsAddEmbedHosts`, `OrganizationsListEmbedHosts`, `OrganizationsRemoveEmbedHost` and `PlatformWebhooks*` endpoints.
- The generator fix in `scripts/patch-spec.sh` names the enum of a constant `error` property `<Schema>ErrorCode` when a schema `<Schema>Error` exists. This adds `AlreadyActiveSubscriptionErrorCode` and avoids a duplicate type name.
- The spec patch drops the placeholder webhook example URL from schema examples, so the generated doc comments no longer contain it.

## v0.6.3, 2026-12-29

- The doc comment on `WebhookSubscriptionCreatedPayload` now says the subscription `status` is `active`, or `trialing` if it starts with a trial. It no longer says the status might not be `active` yet.
- The doc comments on the `Anonymize` field of `CustomersDeleteParams` and `CustomersDeleteExternalParams` now say the customer's member records are anonymized too.
- No types, fields or signatures changed.

## v0.6.2, 2026-12-18

- The doc comment on `CustomerSeat.CustomerId` now says it is the billing customer (purchaser). It no longer describes the `member_model_enabled` case. The `CustomerSeat.Email` comment drops its `member_model_enabled` note.
- The doc comments on the `MemberId` field of `CustomerSessionCustomerExternalIDCreate` and `CustomerSessionCustomerIDCreate` now say the owner member is used when none is given. They no longer mention `member_model_enabled`.
- The doc comments on `CustomerSessionsCreate` and its `WithBody` and `WithResponse` variants, in `ClientInterface`, `ClientWithResponsesInterface`, `Client` and `ClientWithResponses`, now say the call always creates a member session for the owner member.
- No types, fields or signatures changed.

## v0.6.1, 2026-12-17

- Regenerated the generated code (2 files changed, 6 insertions(+), 3 deletions(-)).
- `ScopeIdentityTokensWrite`: added.

## v0.6.0, 2026-12-16

- Breaking: changed the `ClientId` and `ClientSecret` fields of `RevokeTokenRequest` from `string` to `*string`. Both are now optional and use `omitempty` in JSON. Callers that assign plain strings must pass pointers.

## v0.5.2, 2026-12-11

- Marked the `Socials` field as deprecated in `Organization`, `OrganizationCreate` and `OrganizationUpdate`. The upstream spec deprecates it without giving a reason. The field itself is unchanged.
- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12. This picks up the standard library `net/http` fixes for GO-2026-7049, GO-2026-7051 and GO-2026-7052 reported by govulncheck.
- Updated `Dockerfile.dev` and the setup reference to Go 1.26.12.

## v0.5.1, 2026-12-02

- Added the `IdTokenSignedResponseAlg` field to `OAuth2ClientConfiguration` and `OAuth2ClientConfigurationUpdate`. It is an optional pointer that defaults to RS256 on the server.
- Added the string types `OAuth2ClientConfigurationIdTokenSignedResponseAlg` and `OAuth2ClientConfigurationUpdateIdTokenSignedResponseAlg`, each with a `Valid` method and the constants `...ES256` and `...RS256`.
- Added the `ScopeCatalogsRead` (`"catalogs:read"`) and `ScopeCatalogsWrite` (`"catalogs:write"`) constants. `Scope.Valid` now returns true for both.
- Moved the `BenefitSlackSharedChannelUpdateMetadata1` to `BenefitSlackSharedChannelUpdateMetadata3` types, `BenefitSlackSharedChannelUpdate_Metadata_AdditionalProperties`, `BenefitSlackSharedChannelUpdateType`, `BenefitSortProperty` and `BenefitSubscriberOrganization` between generated files. Their definitions did not change.

## v0.5.0, 2026-11-30

- Breaking: added four methods to the `WebhookInitiatorInterface` interface: `EndpointdisputeCreatedPost`, `EndpointdisputeCreatedPostWithBody`, `EndpointdisputeUpdatedPost` and `EndpointdisputeUpdatedPostWithBody`. Types that implement the interface must add them. `*WebhookInitiator` already has them.
- Added the webhook payload types `WebhookDisputeCreatedPayload` and `WebhookDisputeUpdatedPayload`, with the `WebhookDisputeCreatedPayloadType` and `WebhookDisputeUpdatedPayloadType` string types and the constants `WebhookDisputeCreatedPayloadTypeDisputeCreated` and `WebhookDisputeUpdatedPayloadTypeDisputeUpdated`.
- Added the `WebhookEventTypeDisputeCreated` and `WebhookEventTypeDisputeUpdated` constants.
- Added the request body types `EndpointdisputeCreatedPostJSONRequestBody` and `EndpointdisputeUpdatedPostJSONRequestBody`, and the request builders `NewEndpointdisputeCreatedPostWebhookRequest`, `NewEndpointdisputeCreatedPostWebhookRequestWithBody`, `NewEndpointdisputeUpdatedPostWebhookRequest` and `NewEndpointdisputeUpdatedPostWebhookRequestWithBody`.
- The doc comments on the order finalize methods now say that a `PaymentActionRequired` result needs the customer to authenticate in the customer portal.
- Moved some union helper methods and the `BenefitType` and `BenefitUpdatedEvent` types between generated files. Their signatures did not change.

## v0.4.1, 2026-11-26

- The doc comments on the `BillingAddress` field of `CustomerOrderUpdate` and `OrderUpdate` now say that address fields used for tax calculation can only be updated on draft orders. They used to say these fields cannot be updated. No types, fields or signatures changed.

## v0.4.0, 2026-11-20

- Added the `PaymentTriggerRetryPaymentAlert` constant (`"retry_payment_alert"`). `PaymentTrigger.Valid` now returns true for it.
- Breaking: the `SubscriptionUpdateBase.TrialEnd` field now has the anonymous type `*struct{union json.RawMessage}` instead of `*SubscriptionUpdateBase_TrialEnd`. The generator no longer emits the named type, so `SubscriptionUpdateBase_TrialEnd` is removed.
- Removed the helper methods of `SubscriptionUpdateBase_TrialEnd`: `AsSubscriptionUpdateBaseTrialEnd0`, `FromSubscriptionUpdateBaseTrialEnd0`, `MergeSubscriptionUpdateBaseTrialEnd0`, `AsSubscriptionUpdateBaseTrialEnd1`, `FromSubscriptionUpdateBaseTrialEnd1`, `MergeSubscriptionUpdateBaseTrialEnd1`, and the matching `UnmarshalJSON` and `MarshalJSON` methods. Callers that set `TrialEnd` through them must change their code.
- The doc comments on `EventTypeUpdate.LabelPropertySelector` and `WebhookEndpointUpdate.Name` now say that `null` clears the value. No types or signatures changed there.

## v0.3.2, 2026-11-19

- Added the `RefundPaymentAlreadyRefundedByStripe` type with the `Detail` and `Error` fields, and the `RefundPaymentAlreadyRefundedByStripeError` string type with its constant `RefundPaymentAlreadyRefundedByStripeErrorRefundPaymentAlreadyRefundedByStripe` and a `Valid` method.
- Added the `JSON409` field and the `GetJSON409` method to `RefundsCreateResponse`. `ParseRefundsCreateResponse` now decodes an HTTP 409 JSON response into `JSON409`.
- Added the `SubscriptionStatusTrialEnded` constant (`"trial_ended"`). `SubscriptionStatus.Valid` now returns true for it.
- Moved the union helpers `FromBenefitMeterCreditUpdateMetadata3`, `MergeBenefitMeterCreditUpdateMetadata3`, `FromSubscriptionCustomFieldData1` and `MergeSubscriptionCustomFieldData1` to other generated files. Their signatures did not change.

## v0.3.1, 2026-11-17

- The doc comments on the `BillingAddress` field of `CustomerOrderUpdate` and `OrderUpdate` now say that address fields used for tax calculation cannot be updated. They used to say country and state fields cannot be updated. No types, fields or signatures changed.

## v0.3.0, 2026-11-14

- Breaking: the 2026-10 spec no longer has several operations, so the client lost their methods. Callers of these must remove the calls.
- Removed `Client` and `ClientWithResponses` methods (with their `WithBody` and `WithResponse` variants and the matching `ClientInterface` and `ClientWithResponsesInterface` entries) for metrics dashboards: `MetricsCreateDashboard`, `MetricsGetDashboard`, `MetricsListDashboards`, `MetricsUpdateDashboard` and `MetricsDeleteDashboard`.
- Removed the export methods `MetricsExport`, `CustomersExport` and `SubscriptionsExport`, with `MetricsExportParams`, `MetricsExportParamsTimezone` and its timezone constants, `CustomersExportParams` and the matching response types.
- Removed the customer portal wallet methods `CustomerPortalWalletsList` and `CustomerPortalWalletsGet`, with `CustomerWallet`, `CustomerWalletSortProperty`, `ListResourceCustomerWallet` and `CustomerPortalWalletsListParams`.
- Removed the customer portal order payment methods `CustomerPortalOrdersConfirmRetryPayment` and `CustomerPortalOrdersGetPaymentStatus`, with `CustomerOrderConfirmPayment`, `CustomerOrderPaymentConfirmation`, `CustomerOrderPaymentStatus`, `ManualRetryLimitExceeded` and `CustomerPortalOrdersConfirmRetryPaymentJSONRequestBody`.
- Removed the dashboard types `MetricDashboardCreate`, `MetricDashboardSchema`, `MetricDashboardUpdate` and `MetricsCreateDashboardJSONRequestBody`.
- The generator rewrote and moved much of the generated code across `client_*.gen.go`, including the benefit grant webhook types. The apidiff report lists no other removed or changed exported names.

## v0.2.0, 2026-11-13

- Breaking: `WebhookEndpointCreate.Format` now has the new type `WebhookEndpointCreateFormat` instead of `WebhookFormat`, and `WebhookEndpointUpdate.Format` is now `*WebhookEndpointUpdateFormat` instead of `*WebhookFormat`. Code that assigns a `WebhookFormat` value to either field must convert it, for example `WebhookEndpointCreateFormat(f)`. Untyped constants and the new constants below still work.
- Added `WebhookEndpointCreateFormatDiscord`, `WebhookEndpointCreateFormatRaw` and `WebhookEndpointCreateFormatSlack`, with `WebhookEndpointCreateFormat.Valid`. The create type has no `mcp` value.
- Added `WebhookEndpointUpdateFormatDiscord`, `WebhookEndpointUpdateFormatRaw` and `WebhookEndpointUpdateFormatSlack`, with `WebhookEndpointUpdateFormat.Valid`.
- Added the `WebhookFormatMcp` constant ("mcp"). `WebhookFormat.Valid` returns true for it. `WebhookEndpoint.Format` still uses `WebhookFormat`, so webhook endpoints returned by the API can have this format.
- The generator moved some union helper methods and types, such as those of `BenefitCreate` and `Order_CustomFieldData_AdditionalProperties`, to other generated files. Their names and signatures are unchanged.

## v0.1.5, 2026-11-11

- The generator now orders the `EventsListParams` fields `OrganizationId` and `Query` differently, and `NewEventsListRequest` writes the query parameters in the matching order. No field was added, removed or retyped, and the set of parameters sent is unchanged.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck. The development image uses `golang:1.26.11-trixie`, and the setup reference in the agent skill names the new version.

## v0.1.4, 2026-11-02

- Added the `RefundReason` constants `RefundReasonTaxRefund` ("tax_refund") and `RefundReasonVatReverseChargeCorrection` ("vat_reverse_charge_correction"). `RefundReason.Valid` returns true for both.
- The doc comments on `DiscountFixedCreate` and `DiscountUpdate` now read "defines model for ...", because the spec dropped their descriptions.

## v0.1.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `polar`, a REST client generated with oapi-codegen from Polar's OpenAPI 3.1.0 document, API version `2026-10`, at https://raw.githubusercontent.com/polarsource/polar/main/docs/openapi/2026-10.openapi.json. It covers all 190 REST operations across 128 paths, including products, customers, subscriptions, checkouts, orders, benefits, usage events and webhook management.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` selects the newest spec version already effective in the current UTC month, normalizes scalar-or-array query filters and regenerates the client. Future versions are excluded, and the spec is not committed.
