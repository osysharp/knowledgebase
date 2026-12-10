# Osysharp.KnowledgeBase — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AddKnowledgeCategory(…)` → `KnowledgeCategory.Create(…)`
  - `AddKnowledgeSection(…)` → `KnowledgeSection.Create(…)`
  - `ApplyKnowledgeStep(step)` → `step.Apply()`
  - `ArchiveKnowledge(…)` → `KnowledgeArticle.Archive(…)`
  - `BodyOf(r)` → `r.BodyMarkdown()`
  - `DeleteKnowledgeCategory(…)` → `KnowledgeCategory.DeleteIfEmpty(…)`
  - `DeleteKnowledgeSection(…)` → `KnowledgeSection.DeleteIfEmpty(…)`
  - `DiscardKnowledgeDraft(draft)` → `draft.Discard()`
  - `DiscardKnowledgeVersion(…)` → `KnowledgeRevision.DiscardFromDesk(…)`
  - `EditKnowledgeCategory(…)` → `KnowledgeCategory.Change(…)`
  - `EditKnowledgeSection(…)` → `KnowledgeSection.Change(…)`
  - `KnowledgeArticleNow(…)` → `KnowledgePage.ForArticle(…)`
  - `KnowledgeArticleView(…)` → `KnowledgeArticle.View(…)`
  - `KnowledgeBodyText(…)` → `KnowledgeArticle.BodyText(…)`
  - `KnowledgeByMeaning(…)` → `KnowledgeArticle.SearchByMeaning(…)`
  - `KnowledgeCategoryNow(…)` → `KnowledgePage.ForCategory(…)`
  - `KnowledgeDeskPath(…)` → `KnowledgePlaces.DeskPath(…)`
  - `KnowledgeDeskStep(…)` → `KnowledgeArticle.TakeDeskStep(…)`
  - `KnowledgeDeskWindow()` → `KnowledgeArticleHead.DeskWindow()`
  - `KnowledgeDraft(article, …)` → `article.Draft(…)`
  - `KnowledgeDraftFrom(earlier)` → `earlier.DraftAgain()`
  - `KnowledgeFrontNow()` → `KnowledgePage.ForFront()`
  - `KnowledgeHeadFor(…)` → `KnowledgeHeadLine.ForReader(…)`
  - `KnowledgeHits(…)` → `KnowledgeArticle.Hits(…)`
  - `KnowledgeHitsOf(…)` → `KnowledgeArticle.HitsOf(…)`
  - `KnowledgeInList(…)` → `KnowledgeArticleHead.IsInList(…)`
  - `KnowledgeLanguageOrSource(…)` → `KnowledgeArticle.LanguageOrSource(…)`
  - `KnowledgeLanguagesOf(…)` → `KnowledgeLanguageState.ForLanguages(…)`
  - `KnowledgeLastTouched(…)` → `KnowledgeVersionHead.LastTouched(…)`
  - `KnowledgeLinksFor(…)` → `KnowledgeArticle.LinksFor(…)`
  - `KnowledgeName()` → `KnowledgePlaces.HelpCentreName()`
  - `KnowledgeOtherLanguage(…)` → `KnowledgeArticle.OtherLanguage(…)`
  - `KnowledgePath(…)` → `KnowledgePlaces.HelpCentrePath(…)`
  - `KnowledgePlacesNow()` → `KnowledgePlaces.Now()`
  - `KnowledgePublishedOf(…)` → `KnowledgeRevision.PublishedOf(…)`
  - `KnowledgeRecent(…)` → `KnowledgeArticle.Recent(…)`
  - `KnowledgeResultsNow(…)` → `KnowledgePage.ForSearch(…)`
  - `KnowledgeRightToLeft(…)` → `KnowledgeArticle.RightToLeft(…)`
  - `KnowledgeRulesNow()` → `KnowledgeRules.Now()`
  - `KnowledgeShelf(…)` → `KnowledgeCategory.Shelf(…)`
  - `KnowledgeShelves(…)` → `KnowledgeCategory.Shelves(…)`
  - `KnowledgeShownVersion(…)` → `KnowledgeVersionHead.ShownFor(…)`
  - `KnowledgeSnippet(…)` → `KnowledgeArticle.Snippet(…)`
  - `KnowledgeTabLabel(…)` → `KnowledgeLanguageState.TabLabel(…)`
  - `KnowledgeVersionFor(…)` → `KnowledgeArticle.VersionFor(…)`
  - `KnowledgeWords(…)` → `KnowledgeArticle.SearchWords(…)`
  - `MoveKnowledgeCategory(…)` → `KnowledgeCategory.Reorder(…)`
  - `NewKnowledgeArticle(section, …)` → `section.NewArticle(…)`
  - `NextKnowledgeNumber(…)` → `KnowledgeRevision.NextNumber(…)`
  - `OpenKnowledgeDraft(…)` → `KnowledgeArticle.OpenDraft(…)`
  - `PlaceKnowledgeArticle(…)` → `KnowledgeArticle.Place(…)`
  - `PublishKnowledge(…)` → `KnowledgeRevision.Publish(…)`
  - `RestoreKnowledge(…)` → `KnowledgeArticle.Restore(…)`
  - `RestoreKnowledgeVersion(…)` → `KnowledgeRevision.RestoreAsDraft(…)`
  - `SaveKnowledgeDraft(…)` → `KnowledgeRevision.SaveDraft(…)`
  - `SearchKnowledge(…)` → `KnowledgeArticle.Search(…)`
  - `SearchableText(…)` → `KnowledgeRevision.SearchableText(…)`
  - `SendKnowledgeBack(version, …)` → `version.SendBack(…)`
  - `SendKnowledgeForReview(draft, …)` → `draft.SendForReview(…)`
  - `StartKnowledgeArticle(…)` → `KnowledgeSection.StartArticle(…)`
  - `SuggestKnowledge(…)` → `KnowledgeArticle.Suggest(…)`
  - `TakeKnowledgeBack(version)` → `version.TakeBack()`
  - `TakeKnowledgeStep(article, …)` → `article.TakeStep(…)`
  - `UniqueKnowledgeSlug(…)` → `KnowledgeArticle.UniqueSlug(…)`
  - `UniqueShelfSlug(…)` → `KnowledgeCategory.UniqueSlug(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.KnowledgeBase@2;`, then the calls above.
- No longer public (only the kit reaches them; an app reads through the help centre's parts and the reads below):
  `KnowledgePlaces.HelpCentreName/Now`, `KnowledgeRules.Now`, `KnowledgeCategory.UniqueSlug`,
  `KnowledgeRevision.SearchableText/PublishedOf/NextNumber`, `KnowledgeArticle.VersionFor/RightToLeft/OtherLanguage/LinksFor/
  Hits/HitsOf/BodyText/Snippet/LanguageOrSource/UniqueSlug/TakeStep`, `KnowledgeArticleHead.IsInList`,
  `KnowledgeLanguageState.ForLanguages/TabLabel`, `KnowledgeVersionHead.ShownFor/LastTouched`,
  and the desk's components `KnowledgeDesk`, `KnowledgeArticleDesk`, `KnowledgeReviewQueue`, `KnowledgeShelvesDesk`, and
  `HelpCentreLayout`.
- `KnowledgeArticleHead.DeskWindow` is a constant (was a function answering 50).
- Server doors that check their caller (the desk's own pages call them): `KnowledgeRevision.SaveDraft/RestoreAsDraft/
  DiscardFromDesk`, `KnowledgeArticle.Place/OpenDraft/TakeDeskStep` (a writer or a reviewer), `KnowledgeSection.StartArticle`
  (a writer or a reviewer), `KnowledgeSection.Create/Change/DeleteIfEmpty`, `KnowledgeCategory.Create/Change/Reorder/
  DeleteIfEmpty` (who manages the knowledge base); `KnowledgePage.ForFront/ForCategory/ForArticle/ForSearch` (anyone: what
  they read is the reader's own); and what the kit's pages work out as they draw — `KnowledgePlaces.HelpCentrePath/DeskPath`,
  `KnowledgeHeadLine.ForReader`, `KnowledgeArticle.SearchWords` (they read nothing a caller may not).
