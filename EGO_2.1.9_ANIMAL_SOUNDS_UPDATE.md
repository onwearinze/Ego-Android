# EGO 2.1.9 — Animal sound integration

- Added all 21 MP3 files supplied in `animal_sounds.zip` to `app/src/main/assets/audio/animals/`.
- Added offline playback mapping in Wonderful World.
- Expanded Wonderful World animal browsing to include the Animals, Birds, and Sea Animals catalogues.
- Added matching playback for available species (including hen→chicken and macaw/parrot→parrots).
- Cards without a matching supplied recording do not display an animal-sound button.
- Nursery rhyme and phonics recordings were left untouched.

Validation: all 21 MP3s were readable by ffprobe; combined HTML JavaScript passed `node --check`; ZIP integrity checked after packaging. Android Gradle build/device installation was not run in this environment.
