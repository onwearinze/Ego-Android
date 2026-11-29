# EGO 2.1.8 — Phonics, Animal World, Maths Shop and Listen & Do

## Phonics blending
- The old grapheme-by-grapheme splitting is no longer used for two-, three- and four-letter word blending.
- All 226 curriculum words (26 two-letter, 100 three-letter and 100 four-letter) now have a pronunciation sequence generated from the CMU pronunciation dictionary and mapped to the bundled offline phoneme recordings.
- Example: `ace` is represented as /eɪ/ + /s/, with the silent final e excluded from the spoken sound sequence.
- The `Blend phonetic sounds` action plays the word's sound sequence once in order, then says the complete word.
- A separate `Spell with letter names` action speaks each written letter name, e.g. A, C, E.
- The individual sound tiles show IPA-style symbols and play the corresponding bundled recording.
- Note: CMUdict is an American English pronunciation source. The IPA display is broad and some words may need a British-English editorial pass where accents differ. The app's existing 44-sound lesson remains the British English teaching model.

## Wonderful World — Animals
- Expanded Animals from 10 cards to every animal image in the app's Animals catalogue: 28 illustrated animals.
- Each card uses the existing catalogue image, name and a short child-friendly fact.
- Animal sound playback is prepared to load local files from `app/src/main/assets/audio/animals/<animal_name>.mp3`.
- **Actual animal recordings are not included in this package yet.** The supplied project had no animal-call recordings. No synthetic beeps or text-to-speech imitations are presented as real animal sounds. The UI only shows the animal-sound button when the matching local recording exists.
- Animals requiring recording files: Alpaca, Bear, Cat, Chicken, Cow, Crocodile, Dog, Donkey, Duck, Elephant, Giraffe, Goat, Goldfish Bowl, Hippopotamus, Horse, Kangaroo, Koala, Lion, Monkey, Mouse, Panda, Pig, Rabbit, Rhinoceros, Sheep, Tiger, Tortoise, Zebra.
- A possible source for real sound effects is the SFXMint CC0 animal soundboard (16 animals); the downloaded files and individual licence/credit details must be verified and bundled before offline playback can be claimed: https://sfxmint.com/soundboard/animals

## Little Maths Shop
- Replaced the repeating eight-item cycle with 40 individually authored shopping challenges.
- The lessons vary between totals, multiplication-by-equal-groups, change, remaining coins, affordability, counting, sharing and simple addition/subtraction.
- Each question has four answer options and a checked numeric answer.

## Listen and Do
- Colour rounds now show the actual colour swatch beside each colour name.
- Animal rounds use catalogue animal illustrations instead of emoji, with four image choices per question.
- Number and letter rounds remain as text choices.

## Verification performed
- JavaScript syntax validation: passed with Node.js `--check`.
- Phonics word coverage: 226/226 words mapped; all sound keys resolve to existing bundled MP3 files.
- `ace` mapping: /eɪ/ + /s/ (audio keys `ai` + `s`).
- Maths shop: 40/40 unique prompts; answer values remain between 0 and 10.
- Animal catalogue: 28 entries; all 28 image paths exist in the package.
- Listen and Do: 40 rounds; colour rounds have colour swatches; animal rounds have image choices.
- Full browser interaction and Android APK build/install were not executable in this environment (no Chromium browser binary or Android SDK/Gradle installation available). Do not treat this source ZIP as a verified installed APK.
