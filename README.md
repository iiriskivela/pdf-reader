# 📄 PDF Text-to-Speech Reader

A simple web application that lets you upload a PDF file and listen to its content read aloud in multiple languages.

## ✨ Features

- 📁 **Easy PDF Upload** - Click a button to select any PDF from your computer
- 🔊 **Text-to-Speech** - Listen to the PDF content read aloud
- 🌍 **10+ Languages** - English, Spanish, French, German, Italian, Portuguese, Japanese, Chinese, Russian, and more
- ⚡ **Speed Control** - Adjust playback speed from 0.5x to 2x
- 🎵 **Pitch Control** - Customize the voice pitch
- ⏸ **Play/Pause/Stop** - Full playback controls
- 📝 **Text Preview** - See the extracted text from your PDF

## 🚀 How to Use

### Option 1: Online (No Installation Needed)
Simply visit: **[Click here to open the app](https://iiriskivela.github.io/pdf-reader/)**

### Option 2: Run Locally
1. Download or clone this repository
2. Open `index.html` in Google Chrome or any modern web browser
3. Click "Choose PDF File" and select a PDF from your computer
4. Select your preferred language, speed, and pitch
5. Click "Play" to start listening

## 💻 System Requirements

- **Browser**: Google Chrome, Firefox, Safari, or Edge (any modern browser with Web Speech API support)
- **No installation required** - everything runs in your browser
- **No internet required** (except for downloading the libraries on first load)

## 🎯 Step-by-Step Instructions for Friends

1. **Open the app**: Click the link above or download the `index.html` file
2. **Upload a PDF**: 
   - Click the purple "📁 Choose PDF File" button
   - Select any PDF file from your computer
   - Wait for it to process (you'll see "Processing PDF...")
3. **Configure Settings** (optional):
   - Select your preferred **Language** from the dropdown
   - Adjust **Speed** (0.5x is slower, 2.0x is faster)
   - Adjust **Pitch** (lower = deeper voice, higher = higher voice)
4. **Listen**:
   - Click **▶ Play** to start listening
   - Click **⏸ Pause** to pause
   - Click **▶ Resume** to continue (after pausing)
   - Click **⏹ Stop** to stop playback
5. **Upload another PDF**: Just select a new PDF and start over!

## ⚙️ Technical Details

- Built with: HTML, CSS, JavaScript
- **PDF Extraction**: [PDF.js](https://mozilla.github.io/pdf.js/) - Mozilla's PDF library
- **Text-to-Speech**: Built-in Web Speech API (available in all modern browsers)
- **No backend needed** - everything runs in your browser locally

## ⚠️ Limitations

- Scanned PDFs (images of text) won't work - the PDF must contain selectable text
- Maximum text supported depends on your browser (usually works with PDFs up to 50+ pages)
- Text-to-speech quality depends on your operating system's voice engine

## 🌐 Browser Support

| Browser | Support |
|---------|---------|
| Chrome | ✅ Full Support |
| Firefox | ✅ Full Support |
| Safari | ✅ Full Support |
| Edge | ✅ Full Support |
| Opera | ✅ Full Support |

## 📝 Troubleshooting

**"Text-to-Speech not supported"**: 
- Try using a different browser (Chrome recommended)

**No text extracted from PDF**:
- Make sure your PDF contains selectable text (not scanned images)
- Try a different PDF file

**Voice sounds robotic**:
- This is normal - it depends on your system's voice engine
- Try adjusting the speed and pitch settings

## 📜 License

Free to use and share!

---

**Made with ❤️ - Enjoy listening to your PDFs!**
