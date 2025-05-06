### Initial the Vue3 project
```
npm create vue@latest  # vue, typescript
npm install  # install all the packages
npm install primevue @primeuix/themes   # install UI package

npm install primeicons
```

### Config project
- In tsconfig.json, add the following complier options to enable import through alias like “@/components/SideBar” 
```
"compilerOptions": {
    "baseUrl": ".", // Base directory for resolving non-relative module names
    "paths": {
      "@/*": ["src/*"], // Alias for the src folder
      "@/components/*": ["src/components/*"], // Alias for the components folder
      "@/views/*": ["src/views/*"] // Alias for the views folder
    },
    "allowJs": true,
    "moduleResolution": "node", // Resolves modules like Node.js
    "strict": true, // Enable strict type-checking
    "esModuleInterop": true,
    "skipLibCheck": true,
    "types": ["vite/client"]
  },

```
- In vite.config.ts, add the following:
```
resolve: {
    alias: {
      "@": fileURLToPath(new URL("./src", import.meta.url)),
    },
    extensions: [".js", ".ts", ".jsx", ".tsx", ".vue"],
  },

```
- Config UI library PrimeVue, automatically import and register PrimeVue components
```
npm i unplugin-vue-components -D
```
- In vite.config.ts, update the following:
```
plugins: [
    vue(),
    Components({
      resolvers: [PrimeVueResolver()], // Use PrimeVueResolver in the plugin
    }),
  ],
```
```
# in main.ts
import { createApp } from "vue";
import PrimeVue from "primevue/config";
import "./style.css";
import App from "./App.vue";

const app = createApp(App);
app.use(PrimeVue);
app.mount("#app");
```
