<div align="center">

# the recursite

This is a 1990s-themed website tucked inside a 2020s one. It is the back room where the small projects live, the ones too little for
the front page that still deserve to be shared with the world.

**Visit it at [recursite.brezgis.com](https://recursite.brezgis.com).**

<img src="docs/demo.webp" alt="Scrolling down the pale-yellow front page, past the list of projects, to the links for the Wii and Roku versions" width="100%">

</div>

It is built (deliberately) in the style of a 1994–96 academic or government "open-file report", with Times New Roman, a pale-yellow
background, a rainbow divider reincarnated in CSS, classic blue hyperlinks, and a fake Windows 95 pop-up window. It is static HTML
with no framework, and every page is hand-authored.

## What is in here

Most of the projects on the front page have repos of their own. These live in this one.

- **[wiicursite](https://recursite.brezgis.com/wiicursite/)** is the whole site again as a Wii menu, with a channel for each project.
- **[rokursite](https://recursite.brezgis.com/rokursite/)** is the whole site again as a city of billboards, after the Roku screensaver.
- **[zillow](https://recursite.brezgis.com/zillow/)** is a parody real-estate listing for the house in
  [my-house](https://github.com/brezgis/my-house).
- **[guestbook](https://recursite.brezgis.com/guestbook/)** is a guestbook, and you should sign it.
- The Miscellaneous pages collect favorite words, links, gifs, figures, videos, quotes, weird journalism, and some things that are
  harder to describe.

<table>
<tr>
<td width="50%" align="center" valign="top">

<img src="docs/wiicursite.webp" alt="Turning a page of the Wii menu and opening the corpora café channel" width="100%">

Every project has its own channel on the Wii menu.

</td>
<td width="50%" align="center" valign="top">

<img src="docs/wii-message-board.webp" alt="Opening a letter from David Hilbert on the Wii Message Board" width="100%">

The Message Board has letters on it, and this one is from David Hilbert.

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

<img src="docs/rokursite.webp" alt="Drifting past the buildings and billboards of a purple city at night" width="100%">

The rokursite drifts through RecurCity at night, and the signs lead to the projects.

</td>
<td width="50%" align="center" valign="top">

<img src="docs/zillow.webp" alt="Scrolling through a parody listing for a four-million-dollar house with half a bathroom" width="100%">

The house is on the market, and it has a levitating robot butler.

</td>
</tr>
</table>

## Turtles all the way down

The 1990s are only the top layer. The rest of this section gives the secrets away.

<details>
<summary>What is underneath</summary>

<p align="center"><img src="docs/brezvax.webp" alt="Logging in to brezvax as a guest in 1984 and starting to read the news" width="100%"></p>

- Hidden in the front page is a door to **brezvax**, a 1984 Usenet site: a
  green-phosphor terminal with a guest login, a newsreader, a mailbox, and a shell.
  Every article is verbatim from Henry Spencer's utzoo tape archive — kremvax and
  all — with only the machine itself invented.
- Hidden in brezvax's shell is a number that should have been disconnected years ago
  (`tip arpa`, or tap root's note on the newsgroup menu). It answers: a Lear Siegler
  ADM-3A on BBN's NCC-TIP, Friday 21 January 1977. `@O 56` opens SUMEX-AIM, the TENEX
  at Stanford. Everything the terminal prints is copied from period documents: the
  TIP's replies and the host addresses from BBN Report 2183 (1975); LOGIN, LOGOUT,
  WHERE, DAYTIME and the error replies from the TENEX Executive Manual (1973) and the
  TENEX source; SUMEX-AIM's herald and its bulletin board, BBD, replayed word for word
  from two sessions recorded there in January 1977; and RFCs 439 (PARRY meets the
  DOCTOR), 527 (ARPAWOCKY), 608 and 706, printed whole by `TYPE`. The script's header
  cites each source. Only the session's own state is not a document: your time of
  day, the job number, and which other hosts refuse. HANG UP climbs back to 1984.

</details>

<details>
<summary>Easter eggs</summary>

- Click **"recurse"** in the epigraph to open `recursion.exe` — a slideshow of recursion comics.
- Click **"Recursite"** in the title to expand it into its own definition, forever.
- View source for a hidden Niklaus Wirth quote.
- The door to 1984 is one letter set in the wrong typeface.

</details>

## Running locally

```sh
git clone https://github.com/brezgis/recursite.git
cd recursite
python3 -m http.server 8000
# open http://localhost:8000
```

There is no build step, because there is nothing to build.

## Comics and licence

The `recursion.exe` slideshow features work by other artists, shown with attribution and
links back to each creator. See [comics/CREDITS.md](comics/CREDITS.md). If you're a
creator and would like your comic removed, please open an issue.

The code is [MIT licensed](LICENSE).

---

*This primitive HTML site was built by a state-of-the-art language model.*
