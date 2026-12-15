# Desktop Scriptures Wiki

Desktop Scriptures is an unofficial, offline-first desktop reader for the Bible, Book of Mormon, Doctrine and Covenants, Pearl of Great Price, Journal of Discourses, Lectures on Faith, and the Joseph Smith Translation - plus, once you switch them on under **Menu → Additional Books**, the Apocrypha of the King James Version and Other Ancient Texts (1 Enoch and the Book of Jasher), clearly labeled as not part of the Standard Works - with personal notes, tags, verse highlighting, a searchable Journal, keyword search, a Topical Guide (each topic opening with hand-picked key scriptures), a Word Study tab showing the Hebrew, Aramaic, or Greek words behind the English (right-click any word and choose Look Up Original Word, or search a word like "Messiah") and what Book of Mormon names like "Shazer" and words like "ziff" may mean - each labeled by how sure that meaning is, with its scholarly sources linked (names are links in the Bible, the Book of Mormon, and the Pearl of Great Price: hover for the meaning, click for the full card - and in the Book of Mormon so are dates like "the fourth day of the first month," which open a card placing them in Israel's calendar beside the holy days of the law of Moses), a Cross-references tab pointing out known parallel passages elsewhere in the corpus (plus any you add yourself - click **Add Cross-reference...** in that tab, or right-click a verse), General Conference and Liahona citations, opt-in AI-assisted search and [[Talk Prep]] (finding scriptures, talks, and articles for a talk or lesson - never writing it), cloud-folder sync, offline text-to-speech, and a handful of opt-in extras.

This wiki covers setup and configuration for anything beyond "install and start reading" - the app itself explains most day-to-day features inline (tooltips, menu labels, etc.), so these pages focus on the parts that benefit from a walkthrough: connecting your own AI endpoint, Talk Prep, setting up sync, the Journal, and the opt-in extras.

![Landing page with the Inspirational Message, Come Follow Me, Scripture of the Day, and Church News boxes](images/landing.png)

## Pages

- **[[Installation]]** - installing the Snap, first launch
- **[[Word Study]]** - the Hebrew and Greek behind the English; names linked throughout the Bible, the Book of Mormon, and the Pearl of Great Price; Book of Mormon words (like ziff); and Book of Mormon dates in Israel's calendar
- **[[AI Integration]]** - connecting your own AI endpoint for AI-assisted search
- **[[Choosing an AI Setup]]** - which AI service and models to use, with step-by-step setups
- **[[Talk Prep]]** - finding scriptures, talks, and articles for a talk or lesson
- **[[Sync]]** - keeping your notes, tags, and highlights in sync across devices
- **[[Landing Page Extras]]** - Church News, Come Follow Me, and Inspirational Message
- **[[Journal]]** - one searchable entry per day, optionally linked to a passage
- **[[Listen]]** - have any chapter read aloud, verse by verse, in a choice of 4 voices (each downloaded once)
- **[[General Conference Reminder]]** - an opt-in heads-up before Conference starts
- **[[Temple Recommend Reminder]]** - an opt-in, offline heads-up before your recommend expires
- **[[Family History Reminder]]** - an opt-in nudge at random, spaced-out intervals

## A note on privacy

Nothing in this app talks to the network unless you specifically turn it on, with one exception (two on Windows and macOS): about once a day the app checks this project's GitHub for new General Conference and Liahona citations (refreshed weekly) and downloads any it finds - only GitHub is contacted, never the Church's or BYU's sites, and you can switch it off under **Menu → View → Download New Talks and Articles**. The Windows and macOS versions also ask GitHub about once a day whether a newer version is out, and show an **Update Available** button on the menu bar when one is - nothing is downloaded or installed for you; switch it off under **Menu → View → Check for App Updates**. (The Linux snap updates itself, so it never checks.) Reading, notes, tags, highlighting, the Journal, search, the Topical Guide, Cross-references, Word Study, and [[Listen]] (text-to-speech) are all fully offline - Listen's voices are a one-time download you start yourself, after which reading aloud is offline too. Sync, the three landing-page extras (Church News, Come Follow Me, Inspirational Message), and the General Conference reminder are each their own opt-in toggle, off by default - see their pages above for exactly what each one does when enabled. The Temple Recommend reminder is opt-in the same way, but doesn't even use the network when it's on - it only ever compares the date you enter to today's date. The Family History reminder is opt-in too, and only reaches the network when you click its link to FamilySearch - the reminder itself, and the random scheduling behind it, is entirely local. AI-assisted search and [[Talk Prep]] send what you ask only to the AI service you set up yourself (nothing leaves your computer with a local one). **Menu → Help → Report a Bug...** sends nothing until you click Submit; it then posts your note and the app's technical log - never your notes or Journal - as a public issue on this project's GitHub, so the problem can be fixed. The full [privacy policy](https://github.com/kz6fittycent/Desktop-Scriptures/blob/main/PRIVACY.md) lists everything the app can send, where it goes, and how to delete your data.

## Other languages

The app is in English only for now. More languages are planned for the future (see the [Roadmap](https://github.com/kz6fittycent/Desktop-Scriptures#roadmap)), one at a time: the app's menus and screens first, then scripture text in that language as an optional download. Scripture text has to match the Church's published edition word for word, so a language's text is added only with the Church's permission, since it holds the copyright on its translations. The app never machine-translates scripture.

## Questions or issues

Open an issue on the [GitHub repo](https://github.com/kz6fittycent/Desktop-Scriptures/issues).

## Getting help

In the app, **Menu → Help → Wiki...** lists these pages, **Menu → Help → Report a Bug...** reports a problem (no GitHub account needed - just describe what happened, if you like, and click Submit), and **Menu → About** shows the version, licenses, and credits.
