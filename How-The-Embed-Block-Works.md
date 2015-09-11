Because there are so many support questions about the embed block - "can I use this service," etc - I wanted to put down in writing exactly how it works, to help formulate answers to these. There should probably be a public-facing document that details some (or all) of this too.

Generally speaking there are two kinds of embeds out there: iFrames and script tags. 

## iFrame Embeds
iFrames are essentially self-contained web pages in a rectangle within the page. Because they're self-contained, there's little risk that something within the iFrame could adversely affect the page as a whole, so the embed block accepts these as-is, no questions asked. If the service's embed code begins with `<iframe` and ends with `</iframe>`, its good to go. Timeline.js is one example, e.g.:

```
<iframe src='https://cdn.knightlab.com/libs/timeline/latest/embed/index.html?source=0Agl_Dv6iEbDadHdKcHlHcTB5bzhvbF9iTWwyMmJHdkE&font=Bevan-PotanoSans&maptype=toner&lang=en&height=650' width='100%' height='650' frameborder='0'></iframe>
```

## Script Embeds
Script embeds are trickier because they have the ability to interact with our page content, which can cause errors, or worse. If we allowed any script embeds to work without assessment, we'd be risking performance problems which would appear to be our fault even though they actually would not be. There's also a small but real possibility that a script embed could do something actively malicious. Because of this, we only accept script embeds from services that we have explicitly approved. Part of what the embed block does is assess the source of the embed code and determine if its acceptable. Its generally easy to add new services to this list, although we should be a bit careful about what we add - they should be useful services that work well. The embed code for these can differ quite a bit from service to service. Here's a list of the ones we support right now:

- Twitter
- Instagram
- Infogram
- Tint
- Medium
- ThingLink
- Pinterest
- Gists
- Ooyala
- Disqus
- Facebook Comments
- Tableau

## SSL Problem
There is one exception to the all-iFrames-are-ok rule. Most of our projects are served securely via SSL — `https://` vs `http://` (CNAME'd organizations are the one exception). Generally speaking, a secure page cannot load an insecure resource from another site. So, if the service does not support secure embeds, it won't work. You can generally figure this out by seeing if the `src` attribute of the iframe begins with `https://`or not. Sometimes the given embed code will have an `http://` URL, but can be changed to an `https://` one to make it work. Sometimes, though, the service simply doesn't support SSL, and in these cases the embed isn't going to work. Most reputable services do support SSL, though, so this should be a rare case.