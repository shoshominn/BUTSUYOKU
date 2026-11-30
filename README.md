# BUTSUYOKU

A small app for keeping track of things you want to buy (ほしいもの) and things you want to do (やりたいこと).

- Add, edit and delete items with a name, price, URL and note
- Paste a URL to fill in the product name and price automatically (from JSON-LD / OGP / microdata, via public CORS proxies)
- Filter by すべて / ほしい / やりたい
- Shows the total price of everything you haven't done yet
- Check an item off to move it to 「叶えた」
- Data is saved in your browser's localStorage
- Supports dark mode and adding to your phone's home screen

## Installing on iPhone

1. Set this repository's **Settings → Pages → Source** to "GitHub Actions"
   (GitHub Pages on a private repository needs a paid plan; on the free plan, make the repository public)
2. When the code lands on `main`, `.github/workflows/pages.yml` publishes it automatically
3. Open `https://shoshominn.github.io/BUTSUYOKU/` in **Safari** on your iPhone
4. Tap the Share button → **Add to Home Screen**

It then launches full-screen like an app and works offline.
Data is stored on the device (data from inside Safari and from the home-screen app is kept separately).
