The project contains 2 components, namely the angular frontend and the firebase emulator backend. During development, ensure both are running to ensure you have what you need.

# Angular component

1. Change directory to `./app` . 
2. Run `npm install` to install all dependencies. Remember to also install the angular CLI via `npm install -g @angular/cli` if you haven't already.
3. Run `ng serve` to start local environment.

# Firebase component

1. Change directory to `./functions`. Run `npm install` to install dependencies.
2. Install firebase CLI via `curl -sL https://firebase.tools | bash` if you haven't already.
3. Change directory back to `./`. Run `firebase emulators:start`. 
4. If you want to save state, remember to add the `--import ./.firebase_export --export-on-exit` flags.

