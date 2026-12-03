---
title: Modifying tagging and posting in Jekyll
author: Jason
layout: post
blogs: work
date: 2026-11-08
tags: jekyll
---

[![ALT-TEXT](/assets/images/filename-thumbnail.jpg)](/assets/images/filename.jpg)

<!--
SYNTAX FOR IMAGES
* use services to create JPG and to create thumbnail that is 720px wide

[![ALT-TEXT](/assets/images/filename-thumbnail.jpg)](/assets/images/filename.jpg)

LIQUID APPROACH
<!-- Recommended Liquid Filter Approach -->
![Alt]({{ '/assets/img/photo.jpg' | relative_url }})
-->

<!--
SYNTAX FOR VIDEO
* convert MOV to mp4 using VLC

<video width="480" height="320" controls="controls" poster="/asseets/images/filename.m4v.png">
  <source src="/assets/media/filename.m4v" type="video/mp4">
</video>

get poster frame using macOS utility
qlmanage -t -s 1920 -o . input.m4v
Here '-s 1920' where 1920 is the width of the video.

* youtube videos; get video ID from YouTube and put this in MD document post

{% include youtube.html id="dQw4w9WgXcQ" %}

-->
