## Регресія v1 → v2 (ті самі тести спринта 4)

| Набір | Tests run | passed | failed | error |
|---|---|---|---|---|
| JUnit на v1 (1.0.0) | 55 | 48 | 7 | 0 |
| JUnit на v2 (2.0.0) | 55 | 49 | 6 | 0 |
| WebDriver на demo | 11 | 11 | 0 | 0 |

### Переходи по кожному тесту

| Перехід | Кількість |
|---|---|
| стабільно | 45 |
| ВИПРАВЛЕНО → кандидат на Verified | 4 |
| НЕ ВИПРАВЛЕНО → кандидат на Reopened | 3 |
| РЕГРЕСІЯ → новий дефект | 3 |

### Тести, що змінили результат або падають

| Клас | Тест | v1 | v2 | Перехід |
|---|---|---|---|---|
| ModelSearchTest | `search_blankQueryReturnsEmpty(String)[1]` | failed | failed | **НЕ ВИПРАВЛЕНО → кандидат на Reopened** |
| ModelSearchTest | `search_blankQueryReturnsEmpty(String)[2]` | failed | failed | **НЕ ВИПРАВЛЕНО → кандидат на Reopened** |
| ModelSearchTest | `sortByRating_descendingThenByFullName` | failed | passed | **ВИПРАВЛЕНО → кандидат на Verified** |
| RatingAggregatorTest | `average_roundsHalfUpToOneDecimal` | failed | passed | **ВИПРАВЛЕНО → кандидат на Verified** |
| RatingAggregatorTest | `topN_includesOnlyModelsWithEnoughVotes(int, boolean)[2]` | failed | failed | **НЕ ВИПРАВЛЕНО → кандидат на Reopened** |
| VoteValidatorTest | `customStopList_replacesDefaultAndRejectsNull` | passed | failed | **РЕГРЕСІЯ → новий дефект** |
| VoteValidatorTest | `validate_boundaryRatingAccepted(int)[2]` | failed | passed | **ВИПРАВЛЕНО → кандидат на Verified** |
| VoteValidatorTest | `validate_stopWordRejected(String)[2]` | passed | failed | **РЕГРЕСІЯ → новий дефект** |
| VoteValidatorTest | `validate_stopWordRejected(String)[3]` | passed | failed | **РЕГРЕСІЯ → новий дефект** |
| VoteValidatorTest | `validate_voteForAnotherModelAccepted` | failed | passed | **ВИПРАВЛЕНО → кандидат на Verified** |

### WebDriver на demo

| Клас | Тест | Результат |
|---|---|---|
| HomePageTest | `tc001_homeShowsThreeBlocks` | passed |
| HomePageTest | `tc002_popularMakeOpensMakePage` | passed |
| HomePageTest | `tc003_popularModelOpensModelPage` | passed |
| HomePageTest | `tc004_overallRatingOpensTable` | passed |
| LoginTest | `tc016_wrongPasswordShowsErrorThenValidLoginClearsIt` | passed |
| ModelPageTest | `tc031_visitorSeesLoginRequiredInsteadOfVoteForm` | passed |
| OverallRatingTest | `tc015_loginKeepsUserOnOverallPage` | passed |
| OverallRatingTest | `tc021_firstPageSortedByRankAscending` | passed |
| RegistrationTest | `tc006_cancelReturnsHomeWithoutCreatingAccount` | passed |
| RegistrationTest | `tc007_passwordMismatchRejected` | passed |
| RegistrationTest | `tc040_registerDisabledUntilAllFieldsFilled` | passed |

<details><summary>Усі JUnit-тести (v1 / v2)</summary>

| Клас | Тест | v1 | v2 | Перехід |
|---|---|---|---|---|
| ExampleTest | `prefixSearchIgnoresCase(String, String)[1]` | passed | passed | стабільно |
| ExampleTest | `prefixSearchIgnoresCase(String, String)[2]` | passed | passed | стабільно |
| ExampleTest | `prefixSearchIgnoresCase(String, String)[3]` | passed | passed | стабільно |
| ExampleTest | `ratingZeroRejected` | passed | passed | стабільно |
| ExampleTest | `weightedAverage` | passed | passed | стабільно |
| ModelSearchTest | `search_blankQueryReturnsEmpty(String)[1]` | failed | failed | НЕ ВИПРАВЛЕНО → кандидат на Reopened |
| ModelSearchTest | `search_blankQueryReturnsEmpty(String)[2]` | failed | failed | НЕ ВИПРАВЛЕНО → кандидат на Reopened |
| ModelSearchTest | `search_commonPrefixReturnsAllMatchesInCatalogOrder` | passed | passed | стабільно |
| ModelSearchTest | `search_prefixIgnoresCase(String, String)[1]` | passed | passed | стабільно |
| ModelSearchTest | `search_prefixIgnoresCase(String, String)[2]` | passed | passed | стабільно |
| ModelSearchTest | `search_prefixIgnoresCase(String, String)[3]` | passed | passed | стабільно |
| ModelSearchTest | `search_prefixIgnoresCase(String, String)[4]` | passed | passed | стабільно |
| ModelSearchTest | `search_substringIsNotPrefix` | passed | passed | стабільно |
| ModelSearchTest | `sortByRating_descendingThenByFullName` | failed | passed | ВИПРАВЛЕНО → кандидат на Verified |
| ModelSearchTest | `sortByRating_returnsNewListAndKeepsInput` | passed | passed | стабільно |
| RatingAggregatorTest | `average_emptyVotesReturnsZero` | passed | passed | стабільно |
| RatingAggregatorTest | `average_isWeightedByReputation(int, int, int, int, double)[1]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_isWeightedByReputation(int, int, int, int, double)[2]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_isWeightedByReputation(int, int, int, int, double)[3]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_isWeightedByReputation(int, int, int, int, double)[4]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_outOfRangeVoteThrows(int, int)[1]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_outOfRangeVoteThrows(int, int)[2]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_outOfRangeVoteThrows(int, int)[3]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_outOfRangeVoteThrows(int, int)[4]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_roundsHalfUpToOneDecimal` | failed | passed | ВИПРАВЛЕНО → кандидат на Verified |
| RatingAggregatorTest | `average_singleVoteEqualsItsRating(int, int)[1]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_singleVoteEqualsItsRating(int, int)[2]` | passed | passed | стабільно |
| RatingAggregatorTest | `average_singleVoteEqualsItsRating(int, int)[3]` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_equalRatingsOrderedByFullName` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_includesOnlyModelsWithEnoughVotes(int, boolean)[1]` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_includesOnlyModelsWithEnoughVotes(int, boolean)[2]` | failed | failed | НЕ ВИПРАВЛЕНО → кандидат на Reopened |
| RatingAggregatorTest | `topN_includesOnlyModelsWithEnoughVotes(int, boolean)[3]` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_includesOnlyModelsWithEnoughVotes(int, boolean)[4]` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_nonPositiveSizeReturnsEmptyList(int)[1]` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_nonPositiveSizeReturnsEmptyList(int)[2]` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_returnsBestModelsByRatingDescending` | passed | passed | стабільно |
| RatingAggregatorTest | `topN_sizeLargerThanEligibleReturnsAllEligible` | passed | passed | стабільно |
| VoteValidatorTest | `containsStopWord_partOfWordIgnored(String)[1]` | passed | passed | стабільно |
| VoteValidatorTest | `containsStopWord_partOfWordIgnored(String)[2]` | passed | passed | стабільно |
| VoteValidatorTest | `containsStopWord_partOfWordIgnored(String)[3]` | passed | passed | стабільно |
| VoteValidatorTest | `customStopList_replacesDefaultAndRejectsNull` | passed | failed | РЕГРЕСІЯ → новий дефект |
| VoteValidatorTest | `validate_boundaryRatingAccepted(int)[1]` | passed | passed | стабільно |
| VoteValidatorTest | `validate_boundaryRatingAccepted(int)[2]` | failed | passed | ВИПРАВЛЕНО → кандидат на Verified |
| VoteValidatorTest | `validate_comment200CharsAccepted` | passed | passed | стабільно |
| VoteValidatorTest | `validate_comment201CharsRejected` | passed | passed | стабільно |
| VoteValidatorTest | `validate_emptyOrNullCommentAccepted` | passed | passed | стабільно |
| VoteValidatorTest | `validate_otherUserSameModelAccepted` | passed | passed | стабільно |
| VoteValidatorTest | `validate_outOfRangeRatingRejected(int)[1]` | passed | passed | стабільно |
| VoteValidatorTest | `validate_outOfRangeRatingRejected(int)[2]` | passed | passed | стабільно |
| VoteValidatorTest | `validate_secondVoteForSameModelRejected` | passed | passed | стабільно |
| VoteValidatorTest | `validate_stopWordRejected(String)[1]` | passed | passed | стабільно |
| VoteValidatorTest | `validate_stopWordRejected(String)[2]` | passed | failed | РЕГРЕСІЯ → новий дефект |
| VoteValidatorTest | `validate_stopWordRejected(String)[3]` | passed | failed | РЕГРЕСІЯ → новий дефект |
| VoteValidatorTest | `validate_stopWordRejected(String)[4]` | passed | passed | стабільно |
| VoteValidatorTest | `validate_voteForAnotherModelAccepted` | failed | passed | ВИПРАВЛЕНО → кандидат на Verified |

</details>
