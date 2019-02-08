To get started, the fastest way is to clone the `as2d-example` repo [here](https://github.com/as2d/as2d-example). However there are a lot of steps to start from scratch.

```
git clone https://github.com/as2d/as2d-example.git
```

If you decide to create a new project from scratch, start with npm.

```
npm init
```

Once this is done, install the prerequisite libraries. Please note that `AssemblyScript` is actually a required dependency for the JavaScript linker to do it's job.

```
npm install --save assemblyscript/assemblyscript as2d/as2d
npm install --save-dev typescript parcel-bundler
```

Next, assemble an `AssemblyScript` project.

```
npx asinit .
```

This process scaffolds a bunch of files, and modifies `package.json` to contain some compilation scripts. You should remove the generated `index.js` file because it assumes you are trying to create a node package.

Next, create a `tsconfig.json` file if you are going to write your application in TypeScript. This step is optional.

```
tsc --init
```

Now, modify the `pacakge.json` script files. Currently, `as2d` requires some glue code to be built with the wasm binary when everything is compiled. Include the file `node_modules/as2d/assembly/glue.ts` in your compilation like this:

```
asc node_modules/as2d/assembly/glue.ts assembly/index.ts [other command line args]
```

```json
{
  "scripts": {
    "asbuild:untouched": "asc node_modules/as2d/assembly/glue.ts assembly/index -b build/untouched.wasm -t build/untouched.wat --sourceMap --validate --debug --use Math=JSMath",
    "asbuild:optimized": "asc node_modules/as2d/assembly/glue.ts assembly/index -b build/optimized.wasm -t build/optimized.wat --sourceMap --validate --optimize --use Math=JSMath"   
  }
}
```

The `as2d` library also requires `--use Math=JSMath`. Once this step is completed, the compiler is all setup. The next step is to modify the `assembly/index.ts` file.

```ts
import "allocator/tlsf";
// must use absolute paths
import { getContextById, CanvasRenderingContext2D } from "../node_modules/as2d/assembly/index";

var ctx: CanvasRenderingContext2D;

export function init(): void {
  ctx = getContextById("main");
}

export function update(): void {
  ctx.clearRect(0, 0, 800, 600);
  ctx.fillText("Hello world!", 200, 200);
  ctx.commit(); // always remember to commit, or you will cause a memory leak
}
```

Once the index file is created, the next task is to setup parcel to bundle your module. This can be achieved by using the provided `as2d` glue code. In your web application, create a `src/index.html` file and a `src/index.ts` file. Then, create a canvas element, and a script tag to load the javascript.

```html
<canvas id="as2d" width="800" height="600" />
<script src="index.ts" type="text/javascript"/></script>
```

Parcel should automatically transpile your typescript files.

```ts
// this is a shallow wrapper for the assemblyscript loader
import { instantiateStreaming } from "as2d";
const fs = require("fs");
if (!window.Buffer) window.Buffer = require("buffer").Buffer;
// parcel will inline the module here
const buffer = fs.readFileSync("./build/optimized.wasm");
const blob = new Blob([buffer], { type: "application/wasm" });
const url = URL.createObjectURL(blob);

// define your imports here
const imports = {};
const wasm = await instantiateStreaming(fetch(url), imports);

const canvas = document.querySelector("#as2d");
const ctx = canvas.getContext("2d");

// notify web assembly to manage this context
wasm.useContext("main", ctx);

// once the context is used, the internal `getContextById()` function should now work
wasm.init(); // this is a custom function you must write to get the canvas reference

// use an update function to draw to the screen
wasm.update();
```

These code snippets aren't complete, but they demonstrate the necessary steps currently needed to get up and running.

Once this is all done, compile the web assembly, and run parcel.

```
npm run asbuild
npx parcel src/index.html
```