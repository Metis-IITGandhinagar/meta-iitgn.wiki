### 1. Install Dependencies

Navigate to the root directory of your cloned project and run:

```bash
npm install

```

This command reads your `package.json` and the `package-lock.json` (or `yarn.lock`/`pnpm-lock.yaml`) and downloads all the required libraries into a `node_modules` folder.

---


### 2. Verify the Project

Once the installation is complete, you can start the project to ensure everything is set up correctly:

```bash
npm run dev

```

### Checklist for a Smooth Setup

* **Node Version:** Ensure you are using the correct Node.js version required by the project. You can check the current version with `node -v`. If the project has an `.nvmrc` file, run `nvm use` to automatically switch to the required version.
* **Clean Slate:** If you ever run into "ghost" issues or strange errors after a fresh clone, you can safely reset your environment by deleting the `node_modules` folder and the lock file, then reinstalling:



