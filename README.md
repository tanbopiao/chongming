<h2 align="center">
    <br>
    重明 Chongming — Real-ESRGAN (community revival)
    <br>
    Real-ESRGAN: practical algorithms for real-time image restoration
</h2>
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准

<p align="center">
  <a href="#why-chongming">Why Chongming</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#-quick-inference">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---
**Why Chongming (重明)?** In Chinese legend, the chongming is the divine bird with a double pupil in each eye — the one that sees through any blur. A super-resolution model does exactly that: it restores clarity to images the world gave up on. The name honors the tool's essence.

This is a **community revival** of [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) — the practical restoration algorithm for real-time image super-resolution, with trained models for general scenes and anime, portable Windows executables, and video inference support.

The upstream project has been effectively dormant: the last commit to `main` was April 2024, the last release v0.3.0 shipped September 2022, and **62 pull requests** sat unreviewed while 587 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `a4abfb29` (2024-04-03), preserving full history and the original BSD 3-Clause license.
- **Triage**: all 62 open pull requests were reviewed and triaged; same-problem clusters are being merged into the best implementation, security and dependency fixes land first.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md) (English) and [README_CN.md](README_CN.md) (简体中文).

## Dependencies and installation

```bash
# pip

![upstream](https://github.com/xinntao/Real-ESRGAN) · license `BSD-3-Clause` · community preservation fork

pip install realesrgan

# from source
git clone <this repository>
cd <repository directory>
pip install -r requirements.txt
```

Pre-trained models are downloaded automatically on first run, or manually from the [model zoo](docs/model_zoo.md).

## Quick inference

```bash
# general images
python inference_realesrgan.py -n RealESRGAN_x4plus -i inputs.jpg -o results.jpg

# anime images
python inference_realesrgan.py -n realesr-animevideov3 -i inputs.jpg -o results.jpg

# video
python inference_realesrgan_video.py -n realesr-animevideov3 -i input.mp4 -o output.mp4
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. See the triage notes in the repository discussions for how same-problem clusters are merged.

## Acknowledgments

Real-ESRGAN was created by [Xintao Wang](https://github.com/xinntao) with contributions from the [ARC (Tencent ARC) team](https://github.com/TencentARC) and hundreds of community members. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [BSD 3-Clause License](LICENSE) (Copyright (c) 2021, Xintao Wang). Upstream copyright and license are preserved in full.


## FAQ

**What is chongming?**
Chongming (chongming) is a community revival of [Real-ESRGAN](github.com/xinntao/Real-ESRGAN) maintained by the tanbopiao preservation network, kept aligned with the network's curation standard and actively maintained.

**How does this relate to the upstream project?**
All credit for the original project belongs to the upstream authors. This repository preserves their work with attribution and license intact, and adds ongoing maintenance on top; it is not affiliated with or endorsed by the upstream project.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**What license does it use?**
The upstream BSD-3-Clause license is preserved as-is.

<!-- PORTAL:START (auto portal links, do not remove) -->

---
<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->
---

> ⚡ 作者推荐：本项目作者在用 [爻枢算力通道](https://token.yaoshu.cc/j/Z5YUGGGL)（多模型统一供给、多线路自动切换、价格更低、花费逐笔可查）。上方为带分成的邀请链接，仅供需要算力通道的朋友参考，与本项目功能无关。

## Agent 一键接入

```bash
pip install realesrgan
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
