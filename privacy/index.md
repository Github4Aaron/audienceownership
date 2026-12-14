---
layout: default
title: "Privacy"
description: "What this site collects, who handles it, and how to get your email address removed."
permalink: /privacy/
image: /assets/img/walnut-desk.jpg
---
{%- if site.umami_website_id != "" -%}
{%- assign privacy_lede = "Very little. No ads, no tracking pixels, no cookies. Just a cookie-free visitor count. Here's the whole list, in plain English." -%}
{%- else -%}
{%- assign privacy_lede = "Very little. No ads, no tracking pixels, no analytics. Here's the whole list, in plain English." -%}
{%- endif -%}
{% include hero.html img="/assets/img/walnut-desk.jpg" kicker="Privacy" title="What this site collects" lede=privacy_lede %}

<article class="article w">
<div class="prose" markdown="1">

## If you subscribe

When you join the weekly email, your email address goes to [Kit](https://kit.com), the email service that sends it. I use it only to send the newsletter and the free checklist. I don't sell or share your address.

To leave, click "unsubscribe" at the bottom of any email. To ask for your address to be deleted, reply to any email. Kit's own handling of your data is set out in [Kit's privacy policy](https://kit.com/privacy).

## When you visit

This site is hosted on GitHub Pages. GitHub says that when a GitHub Pages site is visited, the visitor's IP address is logged and stored for security purposes ([GitHub Docs](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)).
{% if site.umami_website_id != "" %}
To see how many people read the site and which pages they find useful, I use [Umami](https://umami.is), a privacy-focused visitor counter. It sets no cookies. It records the page you view, the site that sent you here, and general details such as your browser, device type and country. To tell one visitor from another without cookies, Umami makes an anonymous code from your IP address and browser details plus a secret that changes every month, so visits can't be linked from one month to the next ([Umami's metric definitions](https://docs.umami.is/docs/metric-definitions)). Umami says its analytics don't store visitor IP addresses as fields in its records ([Umami privacy policy](https://umami.is/privacy)). I never see your name, email or IP address, and the counts are kept for six months.

This site adds no ad trackers and no cookies of its own, and its fonts are served from this site rather than a third party.
{% else %}
This site adds no analytics, ad trackers or cookies of its own, and its fonts are served from this site rather than a third party.
{% endif %}

## The quiz and the checklist

The [Platform Risk Score](/risk-score/) and the [checklist](/checklist/) run entirely in your browser. Your answers and ticks are never sent anywhere. The checklist remembers your ticks in your own browser so you can come back to them; clearing your browser's site data removes them.

## Links to other sites

Posts link to their sources, and "Join Riftn" buttons use my referral link ([here's exactly what I earn](/riftn/#disclosure)). Other sites have their own privacy rules once you leave this one.

</div>
</article>
