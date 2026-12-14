+++
date = '2026-12-13T23:18:59+08:00'
title = 'How I build this website'
categories = ['essays']
tags = ['Hugo','English']
+++
Background:
    Today I plan to build my blog website. It benefits me a lot because it not only encourage me to study more and think deeper, but also serve like a notepad keeping my notes. I started, soon faced problems.

Problem:
    Why I download a 'extended' version but the version information told me it not?

The formate of date: date = '2026-12-13T23:18:59+08:00'. It's obvious that every piece represents. What deverse noticing is that Hugo defaults to not post the article whose date is in future. For example, it is 2026/12/14, I create a markdown file and the date inside is 2026/12/15. When Hugo succeeds to build, users can's see the article. It seems a bug for new users, but just a feature.