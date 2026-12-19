# Chart.js 折线图采样

折线图从 63 个点压缩到 9 个点时，倒数第二个点上的尖峰可能消失。原因是 JavaScript 算出的 `(61 / 7) * 7` 略小于 61，向下取整让最后一组候选点少了一个。现在 LTTB 直接用采样区间的末点下标作为这组的右边界。

## 复现与验证

在线性 x 轴上放置 63 个点，x 从 0 到 62。只把 x 为 61 的点设为 y = 100，其余点都设为 0。关闭数据解析（`parsing: false`），将 `options.plugins.decimation` 设为 `{enabled: true, algorithm: 'lttb', samples: 9, threshold: 7}`。

原版采样后整条线都在零轴上。修复后仍有 9 个点，保留首尾和尖峰 `(61, 100)`。回归测试还检查了从下标 5 开始的区间。LTTB 仍按三角形面积选点，不保证保留每个局部极值。

在已备好项目依赖和 Chromium 的环境中，运行[采样测试](test/specs/plugin.decimation.spec.js)。

```sh
pnpm exec vitest run --project chromium --browser.headless test/specs/plugin.decimation.spec.js
```

本修改基于 [Chart.js 上游版本 027cc91](https://github.com/chartjs/Chart.js/tree/027cc91d6ef936d545bb4eb630aecf298240c02a)。版权归 Chart.js Contributors 所有，沿用 [MIT 许可](LICENSE.md)。[采样插件](src/plugins/plugin.decimation.js)中的 LTTB 实现源自 Sveinn Steinarsson。
