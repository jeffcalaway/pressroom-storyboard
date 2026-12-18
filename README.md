<p align="center"><img src="images/icon.png" width="128" alt="Storyboard for PressRoom"></p>

<h1 align="center">Storyboard for PressRoom</h1>

<p align="center"><a href="https://github.com/jeffcalaway/pressroom-storyboard/releases/latest"><b>Download Storyboard</b></a> · Google Chrome 120 or later</p>

---

Storyboard is a browser extension for writing down how a website should work, by using it. Press **Record**, do what a visitor would do (open a menu, fill in a form, add something to the cart), and say what should happen. Storyboard saves it as a test that [PressRoom](https://github.com/jeffcalaway/pressroom) can run on the site whenever it changes.

You don't need to know how to code, and you don't need PressRoom yourself. Record the story, export the file, and send it to whoever looks after the site.

## Install

Storyboard isn't in the Chrome Web Store yet, so it's added by hand:

1. [Download the latest release](https://github.com/jeffcalaway/pressroom-storyboard/releases/latest) (the file ending in `.zip`) and open it. You get a folder called **Storyboard**. Keep it somewhere it won't be deleted, such as your Documents folder: Chrome runs Storyboard from it.
2. In Chrome, go to `chrome://extensions`.
3. Turn on **Developer mode** in the top-right corner.
4. Click **Load unpacked** and choose the **Storyboard** folder.
5. To keep Storyboard in view, click the puzzle-piece button in Chrome's toolbar, then the pin next to **Storyboard for PressRoom**.

Microsoft Edge and Brave take the same steps (`edge://extensions`, `brave://extensions`), but they haven't been tested yet.

**To update,** download the new release, replace the **Storyboard** folder with the new one, and click the reload button on Storyboard's card in `chrome://extensions`.

## Record a story

1. Go to the page where the story starts, and click Storyboard in the toolbar. A panel opens beside the page.
2. Click **Record**. The first time on a site, Chrome asks to let Storyboard see it; click **Allow**. The page reloads, and recording starts.
3. Use the page as a visitor would. Each thing you do appears in the panel as a step. Click **×** to take a step back.
4. Under each step, Storyboard lists what it changed on the page: a menu that opened, a message that appeared, a new page. Click **+** next to anything that should happen every time.
5. To check something the list doesn't show, click **Add Outcome**, then click it on the page.
6. Click **Stop**, give the story a name, and click **Export**. Chrome saves a `.pressroom` file.

## Run it in PressRoom

In PressRoom 2.12.0 or later, add a **Test Interactions** step to a workflow and click **Import** in its settings. PressRoom plays the story in a browser of its own and checks each outcome. See [PressRoom's guide](https://github.com/jeffcalaway/pressroom#workflows).

## Privacy

- **Passwords and card numbers are never recorded.** Storyboard notes that something was typed there, and PressRoom asks for the value when the test is set up.
- **Other text you type that looks private,** such as an email address, starts left out of the file. You choose whether to include it before exporting.
- **Storyboard only sees the site you're recording,** and only after you click **Allow**.
- **Nothing is sent anywhere.** Your story stays in your browser until you export it, and the file goes where you save it. There's no account and no tracking.

## Good to know

- **You may be signed in; PressRoom isn't.** Storyboard records in your own browser, so if you're signed in to the site, the story is too. PressRoom plays it signed out unless its step has a login.
- **One tab, one site.** Steps in other tabs, or in parts of the page that come from another site, aren't recorded.
- **A page that takes more than 10 seconds to open** after your last click may be recorded as a separate visit to its address.

## License

Storyboard for PressRoom is free to use, including for work and on client sites. It isn't open source: see [LICENSE.md](LICENSE.md). Its icons include Lucide's (ISC license); see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
