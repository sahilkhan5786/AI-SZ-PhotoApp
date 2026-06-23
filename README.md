# AI Photo App — Setup Guide

Ye Android app **AI se naya photo generate** karti hai (text-to-image), Hugging Face Inference Providers API ka use karke.

> **Note**: Pehle "Enhance Photo" feature bhi planned tha, lekin jis model (Real-ESRGAN) ka socha tha woh Hugging Face ke kisi bhi Inference Provider par actually deployed nahi hai — sirf manual self-hosting ke liye available hai. Isliye abhi sirf Generate feature hai. Enhance baad mein Replicate jaisi alag service se add ki ja sakti hai.

## App ka Structure

```
AIPhotoApp/
├── app/
│   ├── build.gradle.kts          → Dependencies (Compose, OkHttp, etc.)
│   └── src/main/
│       ├── AndroidManifest.xml   → Permissions (Internet, Storage for older Android)
│       └── java/com/example/aiphotoapp/
│           ├── MainActivity.kt           → Navigation host
│           ├── ui/
│           │   ├── HomeScreen.kt         → Landing screen (Generate button)
│           │   ├── GenerateScreen.kt     → Text-to-image screen
│           │   └── theme/                → App ka color/font theme
│           ├── network/
│           │   └── HuggingFaceApi.kt     → API call (generateImage)
│           └── data/
│               └── ImageUtils.kt         → Image bitmap/save helpers
```

## Step 1: Android Studio Install Karein

Agar already nahi hai, to [Android Studio](https://developer.android.com/studio) download aur install karein (free hai).

## Step 2: Project Open Karein

1. Android Studio kholen
2. "Open" par click karein
3. Ye `AIPhotoApp` folder select karein
4. Gradle sync hone ka wait karein (pehli baar internet chahiye, kuch minute lagenge)

## Step 3: Hugging Face Token Lein

1. https://huggingface.co par free account banayen
2. Settings → **Access Tokens** → "New token" → naam dein → **Write** permission select karein → Generate karein
3. Token copy kar lein (shuru `hf_...` se hota hai)

## Step 4: Token Ko App Mein Add Karein

**IMPORTANT: Token ko kabhi seedha code mein paste na karein** — agar app GitHub par share ki to token leak ho jayega.

1. Android Studio mein project ke root folder mein `local.properties` naam ki file dhundein (ya banayen agar nahi hai)
2. Us file ke end mein ye line add karein:
   ```
   HF_API_TOKEN=hf_aapka_actual_token_yahan
   ```
3. File save karein. Gradle ye automatically `BuildConfig.HF_API_TOKEN` mein convert kar dega (already code mein wired hai — `app/build.gradle.kts` dekhen).

## Step 5: Run Karein

1. Apna Android phone USB se connect karein (Developer Options + USB Debugging ON karein), YA Android Studio ka built-in Emulator use karein
2. Top par green "Run" (▶️) button dabayen
3. App install ho jayegi aur khul jayegi

## Model Jo Use Ho Raha Hai

- **Text-to-Image (Generate)**: `black-forest-labs/FLUX.1-schnell` — fast, free-tier friendly, aur `hf-inference` provider ke through actually deployed

Agar model "loading" error de (pehli call par aksar hota hai), 20-30 second wait karke dobara try karein — Hugging Face free tier par model "cold start" leta hai.

## Important Notes

- **Free tier limits**: Hugging Face free account ko **100K monthly Inference credits** milte hain — testing/personal use ke liye kaafi hain, lekin bohot zyada users ke liye nahin (production app ke liye PRO ya dedicated Endpoint chahiye hoga)
- Agar rate limit ya error aaye, code mein already error message dikhane ka logic hai (screen par red text mein)
- Generated/enhanced photos device ki Gallery mein `Pictures/AIPhotoApp` folder mein save hoti hain

## Aage Kya Improve Kar Sakte Hain

- **Photo Enhance feature add karna**: Replicate API (jaise `nightmareai/real-esrgan` model) use karke — ye actually upscaling provide karta hai
- Multiple AI models ka option dena (user choose kar sake)
- Image editing (crop, filters) add karna
- Generation history save karna (Room database)
- Better error handling aur retry logic
- App icon aur splash screen customize karna

Koi bhi error aaye ya kuch samajh na aaye, bas batayen — main step by step help kar dunga.
