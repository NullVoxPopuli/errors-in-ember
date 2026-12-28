---
title: "`@embroider/compat` is too old for ember-source 7"
stage: build
messages:
  - text: "ENOENT: no such file or directory, open '${path}/ember-source/dist/ember-template-compiler.js'"
    package: "@embroider/compat"
    versions: ">=3.7.0 <4.1.17"
    note: 'With ember-source 7.0.0 or newer. The stack trace has `CompatApp.combinedVendor`. In a Vite build, "vite build failed" follows it.'
fixes:
  - kind: realign-dependencies
    packages:
      "@embroider/compat": "^4.1.17"
      "@embroider/core": "^4.4.7"
      "@embroider/vite": "^1.7.2"
    steps: |
      Upgrade the Embroider packages together. Check the lockfile too, because a range such as `^4.1.0` can still be locked to an old version.
conflicts:
  - packages:
      "@embroider/compat": ">=3.7.0 <4.1.17"
      ember-source: ">=7.0.0"
reproductions:
  - packages:
      "@embroider/compat": "4.1.16"
      ember-source: "7.5.0"
    project: |
      npx --yes ember-cli@6.12.0 new my-app --lang en --skip-git --pnpm
      cd my-app
      pnpm add --save-dev ember-source@7.5.0 @embroider/compat@4.1.16
    run: pnpm vite build
related:
  - template-compiler-of-undefined
  - template-compiler-too-old
  - embroider-vite-prebuild-failed
  - ember-cli-cleanup-error
---

For an `ember-source` that is a v2 addon, `@embroider/compat` copies the template compiler into the vendor files. ember-source 7.0.0 no longer has `dist/ember-template-compiler.js`. Version 4.1.17 skips the copy for those versions.
