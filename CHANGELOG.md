# Changelog

## 0.3.0 - 2026-12-25

- `com.fopost:fopost-java` is pinned to 0.4.0, whose `Platform` list covers every network the API
  serves, LinkedIn Pages included.
- **Breaking:** removed the article receiver: `ArticlePublishedHandler`,
  `FoPostArticlePublishedEvent`, `FoPostArticleController` and the `fopost.blog.*` properties. It
  served the retired website blog target; the API no longer sends `article.published`.
- Patched jackson, log4j and tomcat are pinned over the Boot BOM.

## 0.2.0 - 2026-10-18

- Receive blog articles: an article receiver mapped at `fopost.blog.webhook-path` whenever
  `fopost.blog.website-secret` is set. It verifies each delivery through the parent SDK, answers
  `article.test`, and hands `article.published` to an `ArticlePublishedHandler` bean and a
  `FoPostArticlePublishedEvent`.
- The `blog()` resource is reachable through the auto-configured `FoPost` bean, with
  `com.fopost:fopost-java` pinned to 0.3.0.
