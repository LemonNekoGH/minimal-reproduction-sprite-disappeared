# minimal-reproduction-sprite-disappeared

> [!WARNING]
> This project has been archived and is no longer maintained. Try [vue3-pixi](https://github.com/hairyf/vue3-pixi) ≥0.9.3 instead!

Minimal reproduction of a [vue3-pixi](https://github.com/hairyf/vue3-pixi) `^0.9.1` bug: unmounting a sprite with `v-if` called `texture.baseTexture.destroy()`, so sibling sprites that shared the same texture disappeared.

Related fix: [hairyf/vue3-pixi@a4328b1](https://github.com/hairyf/vue3-pixi/commit/a4328b1) in [v0.9.3](https://github.com/hairyf/vue3-pixi/releases/tag/v0.9.3) (*Destruction error of sprites with the same texture*). There is no linked Issue or PR.

## Reproduce

```sh
pnpm i
pnpm dev
```

Four sprites share `src/assets/texture.png`. Click `remove` on one of them. The other three vanish.

Pinned to `pixi.js ^7.4.2` and `vue3-pixi ^0.9.1`.
