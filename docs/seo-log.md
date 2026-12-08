# SEO daily log

## 2026-12-08
Red: none attributable to the site. All live checks (up_*, redirect_*, soft_404, reports_noindex, sample_meta) could not run: this cloud session's network policy blocks yessherlock.com ("agent proxy: no rule or network setting allows this host", HTTP 403 on CONNECT). The check results are an artifact of the sandbox, not the site.
Changed: unknown, no valid baseline this run.
Sitemap: unknown (sitemap not reachable)
Search Console: not connected
PR: this docs-only log entry
Needs owner: add yessherlock.com (and www) to the allowed hosts of the scheduled task's cloud environment so the daily check can reach the live site; until then these runs cannot verify anything. Open PR for 2026-10-24 daily log is still unmerged.
