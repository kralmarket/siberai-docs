# Secure coding basics

Two classes of bug still earn a disproportionate share of incident reports: **SQL injection** and **cross-site scripting (XSS)**. Both happen when untrusted input is treated as code — a query in the first case, a script or markup in the second. The fixes are not secret. They are consistency.

This chapter is for people who maintain applications, not for people looking for a payload library. You will not find attack strings here.

## SQL injection: the actual fix

The reliable control is **parameterized queries** (sometimes called prepared statements) in a well-tested database library. User input becomes a *value*, not part of the query string.

Do not build SQL with string concatenation, even if you have “escaped” the input yourself. Escaping is easy to get wrong in edge cases (encodings, second-order input, the next developer’s edit). An allow-list for the few places you must change query *structure* (for example a sort column name) is safer than interpolation.

Object-relational mappers help only if you use them as intended. Raw query APIs exist in most ORMs; treat those as carefully as hand-written SQL.

Defence in depth can include a least-privilege database account (the app cannot drop tables; the reporting user cannot write), but privilege reduction is not a substitute for parameterization.

## XSS: the actual fix

Encode or otherwise make output **context-safe** at the boundary where data becomes HTML, an HTML attribute, JavaScript, or a URL. Frameworks that treat templates as data-first (and that escape by default) are the usual path. Turning off auto-escaping to “make the page pretty” is how this class returns.

Distinguish stored, reflected and DOM-based XSS only so that you know where to put the fix. The control is still: do not let untrusted data become executable context. A Content Security Policy can reduce the blast radius of a mistake; it does not make unsafe HTML concatenation acceptable. See [HTTP security headers](security-headers.md).

If you must allow a subset of HTML (a rich-text field), use a maintained sanitizer with a documented allow-list, and review that list when you add a feature.

## Reviews that catch these bugs

A code review question that works in practice: “Where does this value come from, and in which context is it used?” If nobody can answer, you do not yet understand the change.

Add tests that would fail if someone reintroduces concatenation in a sensitive query, or raw HTML insertion in a template. Automated scanners can hint; they will not read the design.

When you are building a client against an official API, start from the documented usage — for SiberAI, the [documentation](https://siberai.net/en) and [quickstart](https://siberai.net/en/docs/quickstart) — rather than pasting snippets of unknown origin. The [security notes](https://siberai.net/en/security) are also the right place to check before you log request bodies or attach user prompts to a ticket.

Related reading in this handbook: [OWASP Top 10 for defenders](owasp-top-10.md) and [Authorized practice](../practice/authorized-practice.md) if you later test *your* application with written permission.
