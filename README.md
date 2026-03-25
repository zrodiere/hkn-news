# Newsletter generator for the Beta Mu chapter

[Example Newsletter](https://zacharierodiere.com/hkn/newsletters/2026-03-12/news.html).

![March 12 Newsletter](./news.png)

## Setup

Make sure you have a [conda](https://www.anaconda.com/docs/getting-started/miniconda/main) distribution installed, and create your environment with:

```console
conda env create -f hkn-news.yml
```

And then activate it:

```console
conda activate hkn-news
```

## Writing the Newsletter

Edit `content.md`, written in a mixed YAML/Markdown format. Sections are seperated by titles (# ). Look at the current example for inspiration. Adding (Sidebar) in the title puts that section in the sidebar. One good thing to do is to include images, and it's nice to convert PDF posters of chapter events to PNG for inclusion.

```plaintext
# π Day
Date: March 13
Time: 1 PM – 3 PM
Location: TI Plaza (patch of grass next to Van Leer building)
Category: Social
MIGS: 1
Image: https://zrodiere.com/hkn/newsletters/2026-03-12/pi.png

Join us tomorrow to celebrate Pi Day with free pie! While sign-ups are now closed, everyone is welcome to stop by, sample the pies, and enjoy the festivities.
```

## Generating the HTML

Simply execute:

```console
(hkn-news) z@latitude:~/hkn-news$ python newsletter.py content.md 
Newsletter generated successfully → news.html
```

## Sending HTML in Outlook

Here is a tutorial you might find useful: [https://www.youtube.com/watch?v=fUm8UC8ckhM](https://www.youtube.com/watch?v=fUm8UC8ckhM).

And enjoy!