---
title: "PHP 8.2 end of life: why you should upgrade now"
description: "PHP 8.2 reaches end of life on 31 December 2026 and stops receiving security fixes. Is it still safe, which version should you upgrade to, and why AI has made outdated PHP riskier."
date: "2026-12-14"
tags: ["Upgrades", "Maintenance", "Security", "PHP"]
image: "images/blog/php-8-2-end-of-life.jpg"
---

PHP 8.2 reaches end of life on 31 December 2026, and this year that matters more than it used to.

## Is PHP 8.2 still supported?

Until 31 December 2026, yes, but only just. Active support for PHP 8.2 ended at the end of 2024, and since then it has only received security fixes. The end of support date is listed on PHP's official <a href="https://www.php.net/supported-versions.php" target="_blank" rel="noopener">supported versions</a> page. From 1 January 2027 it joins PHP 8.1, 8.0 and 7.4 as an unsupported version: your site will keep working, but no more security fixes will be released for it, however serious the problem.

## Is PHP 8.2 still safe to use?

In October, PHP released emergency fixes for two critical vulnerabilities, nicknamed php2shell, that let attackers run their own code on a server without logging in. PHP 8.2 was still supported, so it received a fix in version 8.2.35. If your site runs an older PHP 8.2 release than that, it's vulnerable and needs updating straight away. I covered what to do in <a href="/blog/critical-php-vulnerabilities-october-2026/">two critical PHP vulnerabilities</a>.

The flaws had been in PHP's code for more than a decade and were found with the help of AI. The security firm Wiz, which was involved in the discovery, <a href="https://www.wiz.io/blog/php2shell-php-rce" target="_blank" rel="noopener">said AI also made it much cheaper to build working attacks</a>, and the Cloud Security Alliance <a href="https://labs.cloudsecurityalliance.org/research/csa-whitepaper-ai-vulnerability-disclosure-bottleneck-202611/" target="_blank" rel="noopener">describes a growing gap</a> between how fast AI finds vulnerabilities in open-source software and how fast maintainers can fix them.

So a fully updated PHP 8.2 site is safe for now, but after 31 December, new flaws might pile up faster than they used to, with no fixes coming. In October the PHP team made an exception and published patches for some versions that had already reached end of life, but that was a one-off for an unusually serious problem.

## What else changes after 31 December

Security is the main reason to upgrade, but it isn't the only thing that changes:

- Hosting providers start retiring PHP 8.2 or charging an extra fee to keep it available
- New versions of plugins, frameworks and packages drop support for it, and Laravel 13 already <a href="https://laravel.com/docs/13.x/releases" target="_blank" rel="noopener">requires PHP 8.3 or newer</a>
- Questions about supported software in security reviews or PCI compliance get harder to answer

Some Linux distributions keep patching older PHP versions for a while, so ask your hosting provider what they plan to do. It might buy you time, but it isn't a long-term plan.

## Should you upgrade to PHP 8.3, 8.4 or 8.5?

If you're upgrading from PHP 8.2 now, aim for PHP 8.4 (supported until the end of 2028) or PHP 8.5 (until the end of 2029). PHP 8.3 is only supported until the end of 2027, so you'd be planning the next upgrade almost straight away. Newer versions also tend to run faster, which helps page speed and server costs.

On WordPress sites, the version you can move to usually depends less on WordPress itself and more on your theme and plugins, so check their compatibility before choosing.

## What can break when you upgrade

Changing the PHP version takes seconds. Making sure the site still works afterwards is the real job. Each new version changes small details that older code can quietly depend on, so a site might look fine after the switch while a checkout or a scheduled task fails in the background. If your error logs already show deprecation warnings on PHP 8.2, those are a good preview of what will need fixing.

Most of the work is usually in the plugins and packages your site is built from. Each one supports its own range of PHP versions, some need updating first, and older sites almost always rely on at least one component nobody maintains anymore. That component has to be replaced or fixed by hand before the upgrade can go ahead.

The biggest risk is doing all of this without a safety net: no test copy of the site, no error monitoring and no way to roll back. That's how a routine upgrade turns into <a href="/blog/emergency-php-checklist/">an emergency</a>. I described the step-by-step process I follow in <a href="/blog/php-8-0-and-8-1-end-of-life/">PHP 8.0 and 8.1 are end of life</a>.

## Updates are part of running a website

PHP is open source, and the community that maintains it only fixes current versions, so keeping up is part of the deal of building on it. Sites that only get updated when a deadline or a security scare forces it fall further behind each time. Regular, smaller updates cost less, and when the next critical vulnerability is announced, the fix is a routine update rather than a rush. This is the kind of <a href="/services/">ongoing maintenance</a> I do for clients.

## What to do now

Check which PHP version your site runs. Most hosting control panels show it on the dashboard, and in WordPress you'll find it under Tools → Site Health → Info → Server.

If you're on PHP 8.2, make sure you're on 8.2.35 or newer in the meantime, ask your hosting provider what happens after 31 December, and plan the upgrade. To see the end of life dates for the rest of your stack, including WordPress, Laravel and MySQL, check the <a href="/tools/eol-tracker/">EoL tracker</a>.

<div class="blog-cta">
<p class="blog-cta-heading">Still on PHP 8.2?</p>
<p>I'll check your code and dependencies, tell you what would block an upgrade to PHP 8.4 or 8.5, and give you a fixed quote before any work starts.</p>
<a href="https://cal.com/phpfixer/introduction?utm_source=phpfixer.com&utm_medium=cta&utm_campaign=intro-call&utm_content=blog-php-8-2-eol" target="_blank" rel="noopener" @click="fathom.trackEvent('blog cta clicked')" class="blog-cta-button">Book a free upgrade check</a>
</div>
