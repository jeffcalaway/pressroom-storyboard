<p align="center"><img src="images/icon.png" width="128" alt="Storyboard for PressRoom"></p>

<h1 align="center">Storyboard for PressRoom</h1>

<p align="center"><a href="https://github.com/jeffcalaway/pressroom-storyboard/releases/latest"><b>Download Storyboard</b></a> · For Google Chrome and Dia on Mac</p>

---

Storyboard is a browser extension for writing down how a website should work, by using it. Press **Record**, do what a visitor would do (open a menu, fill in a form, add something to the cart), and say what should happen. Storyboard saves it as a test that [PressRoom](https://github.com/jeffcalaway/pressroom) can run on the site whenever it changes.

You don't need to know how to code, and you don't need PressRoom yourself. Record the story, export the file, and send it to whoever looks after the site.

## Set up Storyboard

Storyboard isn't in the Chrome Web Store, so your browser needs you to add it yourself. It takes about two minutes, once. It works in **Google Chrome** and **Dia**.

### 1. Download it

[Download the latest release](https://github.com/jeffcalaway/pressroom-storyboard/releases/latest): click **Storyboard-0.2.3.zip** under Assets. Open the downloaded file. You get a folder called **Storyboard**.

### 2. Move the folder to Applications

Drag the **Storyboard** folder into your **Applications** folder. Your browser runs Storyboard from this folder, so it needs a home where it won't be deleted or moved. Don't leave it in Downloads.

### 3. Add it to your browser

1. Click your browser's address bar, type `chrome://extensions`, and press Return. This works in Dia too.
2. Turn on **Developer mode**, the switch in the top-right corner. Three buttons appear below it.
3. Click **Load unpacked**.
4. In the window that opens, click **Applications** in the sidebar, select the **Storyboard** folder, and click **Select**.

**Storyboard – User Story Recorder** now shows in the list. Leave Developer mode on: your browser turns Storyboard off if you switch it off.

### 4. Keep it in your toolbar

- **Chrome:** click the puzzle-piece button at the right of the toolbar, then the pin next to **Storyboard – User Story Recorder**.
- **Dia:** click the extensions button in the toolbar, then pin **Storyboard – User Story Recorder**.

Click Storyboard's icon to start. The panel opens beside the page.

### If something isn't right

- **There's no Load unpacked button.** Developer mode is off. Turn on the switch in the top-right corner of `chrome://extensions`.
- **Your browser warns about extensions in developer mode.** That's because Storyboard isn't from the Chrome Web Store. Keep it on.
- **Storyboard stopped working, or disappeared.** Its folder was probably moved or deleted. Put it back in Applications, then do step 3 again.

### Updating

Download the new release and drag its **Storyboard** folder into Applications. When asked, choose **Replace**. Then quit and reopen your browser. Storyboard keeps its place, and nothing else needs doing.

## Record a story

1. Go to the page where the story starts, and click Storyboard in the toolbar. A panel opens beside the page.
2. Click **Record**. The page reloads, and recording starts.
3. Use the page as a visitor would. Each thing you do appears in the panel as a step. Click **×** to take a step back, or **Pause** to use the page without recording.
4. Under each step, Storyboard lists what it changed on the page: a menu that opened, a message that appeared, a new page. Click **+** next to anything that should happen every time.
5. To check something the list doesn't show, click **Add Outcome** and choose from the library, or search it. Most outcomes then ask you to click the element on the page.
6. Click **Stop**, give the story a name, and click **Export**. Your browser saves a `.pressroom` file.

## Run it in PressRoom

In PressRoom 2.12.0 or later, add a **Test Interactions** step to a workflow and click **Import** in its settings. PressRoom plays the story in a browser of its own and checks each outcome. See [PressRoom's guide](https://github.com/jeffcalaway/pressroom#workflows).

## Privacy

- **Passwords and card numbers are never recorded.** Storyboard notes that something was typed there, and PressRoom asks for the value when the test is set up.
- **Other text you type that looks private,** such as an email address, starts left out of the file. You choose whether to include it before exporting.
- **Storyboard only records the site you start on,** and only while you're recording. Your browser lists it as able to read every site, because it can't know which one you'll pick.
- **Nothing is sent anywhere.** Your story stays in your browser until you export it, and the file goes where you save it. There's no account and no tracking.

## Good to know

- **You may be signed in; PressRoom isn't.** Storyboard records in your own browser, so if you're signed in to the site, the story is too. PressRoom plays it signed out unless its step has a login.
- **One tab, one site.** Steps in other tabs, or in parts of the page that come from another site, aren't recorded.
- **A page that takes more than 10 seconds to open** after your last click may be recorded as a separate visit to its address.

## License

Storyboard for PressRoom is free to use, including for work and on client sites. It isn't open source: see [LICENSE.md](LICENSE.md). Its icons include Lucide's (ISC license); see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
