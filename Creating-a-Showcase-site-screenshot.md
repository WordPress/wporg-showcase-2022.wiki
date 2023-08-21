## How it works

The theme uses live snapshots provided by mShots as the base. However, the service sometimes snaps not-so-great photos. Therefore, we want to save our own snapshots and link them to the post when necessary.

## How to take screenshots

The best and most consistent way is to use Google Chrome Developer tools:

* Open your Google Chrome Web browser and toggle the developer tools.
  * Right click
  * Select "Inspect" from the menu
* Toggle Responsive view
* If you're taking a **desktop-size** screenshot:
  * If you are on a 2x high resolution screen (such as on a Macbook), set Dimensions to 1920 x 1080.
  * If you are on a 1x low resolution screen, set Dimensions to 3840 x 2160. 
  * In practice, both of these should take a screenshot in the same resolution, full 4K resolution of logical pixels.
* If you're taking a **mobile-size** screenshot:
  * If you are on a 2x high resolution screen (such as on a Macbook), set Dimensions to 160 x 300.
  * If you are on a 1x low resolution screen, set Dimensions to 320 x 600. 
* Take a screenshot using Developer Tools built in screenshot service
* Mac: `Command` + `Shift` + `P`
* Type "Capture screenshot"
* Selected it in the menu, hit `Enter`
* The file will be saved to your downloads folder.
* The saved file will be .png, however we want to convert it to .jpg. That will make sure Jetpack serves optimized webp versions.

Repeat this process for both **desktop** and **mobile** sizes.

Note that Firefox can also take screenshots using a similar flow. Here's a demo video showing how to use the Chrome web-inspector: https://d.pr/i/SgJPo8


## Best practices

The goal of taking manual screenshots is to ensure better quality screenshots than those that can be provided by mShots. In that light, the best quality screenshots have these properties:

* Ideally taken on a Mac, since font rendering is very nice there. But this is not a hard requirement, and please use your best judgement looking at the result before submitting: if it's high quality, that's fine.
* Dismiss all cookie notices.
* Dismiss any Cloudflare firewalls or captchas.
* Dismiss any newsletter dialogs.
* If there are advertisements on the website, see if you can *dismiss* them (Google Ads allow dismissal). If they can't be dismissed, just ensure that the ad that gets baked into the screenshot is as tasteful as it can be, you might need to reload the page if an improper one is shown.

In general, use common sense to evaluate the end result, and if your setup doesn't allow a great result, perhaps defer to the mShots default, or ask for assistance.


## How to associate screenshot to Post

* Upload the image to your media library
* Copy `img` URL.
* View Post
* Add custom field `screenshot`, paste `img` URL.
* Save Post