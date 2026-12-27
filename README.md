<p align="center">
  <a href="https://katzeminer.com/news.html"><img src="https://katzeminer.com/img/github/banner.gif" alt="KatzeMiner early beta: three miner cats at a mining rig" width="100%"></a>
</p>

<p align="center"><b>KatzeMiner — Early Beta.</b><br>
Experimental Pearl builds for early testers: new kernels, OC profiles, and pool features before they reach beta and stable.<br>
For everyday 24/7 mining, use the <a href="https://github.com/katzeminer/katzeminer/releases/latest"><b>stable release</b></a> in <a href="https://github.com/katzeminer/katzeminer"><b>katzeminer/katzeminer</b></a>.</p>

<p align="center">
  <a href="https://github.com/katzeminer/katzeminer-earlybeta/releases"><img src="https://img.shields.io/github/v/release/katzeminer/katzeminer-earlybeta?include_prereleases&style=flat-square&label=early%20beta&labelColor=08102B&color=EF761F" alt="Latest early beta"></a>
  <a href="https://github.com/katzeminer/katzeminer/releases/latest"><img src="https://img.shields.io/github/v/release/katzeminer/katzeminer?style=flat-square&label=stable&labelColor=08102B&color=FCBB23" alt="Stable release"></a>
  <a href="https://github.com/katzeminer/katzeminer-earlybeta/releases"><img src="https://img.shields.io/github/downloads/katzeminer/katzeminer-earlybeta/total?style=flat-square&labelColor=08102B&color=EF761F" alt="Early beta downloads"></a>
  <img src="https://img.shields.io/badge/Linux%20·%20Windows%20·%20HiveOS%20·%20mmpOS-F7E7CF?style=flat-square&labelColor=08102B" alt="Platforms: Linux, Windows, HiveOS, mmpOS">
</p>

<h2 align="center"><img src="https://katzeminer.com/img/github/download.gif" alt="The fun cat slams a big MINE button" width="120"><br>Early Beta Downloads</h2>

<p align="center"><a href="https://github.com/katzeminer/katzeminer-earlybeta/releases"><b>Browse early beta releases</b></a> · <a href="https://katzeminer.com/news.html">News &amp; 1-click Copy tables</a> · <a href="https://github.com/katzeminer/katzeminer/releases/latest">Back to stable</a></p>

<div align="center">

| Channel | Repository | What it is |
|---|---|---|
| **Early beta** | **[katzeminer/katzeminer-earlybeta](https://github.com/katzeminer/katzeminer-earlybeta/releases)** | Experimental builds for testers; real-world watts and stability may still change |
| **Beta** | **[katzeminer/katzeminer](https://github.com/katzeminer/katzeminer)** *(pre-release)* | Graduated builds undergoing wider testing before promotion |
| **Stable** | **[katzeminer/katzeminer](https://github.com/katzeminer/katzeminer/releases/latest)** *(Latest)* | Recommended for everyday 24/7 rigs, docs, and official hashrate tables |

</div>

<details open>
<summary><b>Linux</b></summary>

```sh
tar xf katzeminer-*-linux-x86_64.tar.gz && cd katzeminer
sudo ./katzeminer -a pearl -o stratum+ssl://POOL:PORT -u YOUR_WALLET -w rig1 --oc-profile eff:pro --pool-optimize
```

[Linux guide](https://katzeminer.com/docs/install-linux.html)
</details>

<details>
<summary><b>Windows</b></summary>

1. Unzip the archive and open a script in `pearl\`.
2. Set `WALLET=` and `WORKER=`. Save.
3. Run as **Administrator** for built-in overclocking.

[Windows guide](https://katzeminer.com/docs/install-windows.html)
</details>

<details>
<summary><b>HiveOS</b></summary>

1. Flight sheet → miner **Custom**, algorithm `pearlhash` → paste the `.tar.gz` URL from the release page.
2. Put OC and pool flags in **Extra config arguments** and leave the HiveOS OC panel empty (HiveOS AutoFan stays compatible).
3. To return to stable in shell: `/hive/miners/custom/custom-get <stable URL> -f`.

[Mining OS guide](https://katzeminer.com/docs/hiveos-mmpos.html)
</details>

<details>
<summary><b>mmpOS</b></summary>

1. New **Custom** miner profile → paste the `.tar.gz` URL from the release page.
2. Coin `PRL`, then your pool and wallet.

[Mining OS guide](https://katzeminer.com/docs/hiveos-mmpos.html)
</details>

Replace `YOUR_WALLET` with your address. [Verify downloads](https://katzeminer.com/docs/faq.html#verify-downloads) before running them.

<h2 align="center"><img src="https://katzeminer.com/img/github/hashrate.gif" alt="Katze runs in a hamster wheel wired to a graphics card" width="120"><br>Testing &amp; Feedback</h2>

<p align="center">Found a bug, power mismatch, or great hashrate on your card? Tell us.<br>
Attach your GPU model, NVIDIA driver, OS, flags, and a live redacted log (<code>katzeminer ctl log &lt;TAG&gt;</code>, or <code>katzeminer send-log &lt;TAG&gt;</code> when stopped) in <a href="https://github.com/katzeminer/katzeminer-earlybeta/issues"><b>Issues</b></a>, <a href="https://discord.gg/jQCkXNqNUA"><b>Discord</b></a>, or <a href="https://t.me/katzeminer_chat"><b>Telegram</b></a>.</p>

<p align="center"><img src="https://katzeminer.com/img/github/devfee.gif" alt="Katze cranks a conveyor that feeds kibble from graphics cards to a miner in a 99 % bowl, then eats a single kibble himself. 1 % devfee" width="300"></p>

## Docs

[User guide](https://katzeminer.com/docs/guide.html) · [Pools](https://katzeminer.com/docs/pools.html) · [Options](https://katzeminer.com/docs/options.html) · [Overclocking](https://katzeminer.com/docs/overclocking.html) · [API](https://katzeminer.com/docs/api.html) · [Docker](https://katzeminer.com/docs/docker.html) · [Devfee &amp; Privacy](https://katzeminer.com/docs/devfee.html) · [FAQ](https://katzeminer.com/docs/faq.html)

## Community

[katzeminer.com](https://katzeminer.com) · [Discord](https://discord.gg/jQCkXNqNUA) · [Telegram](https://t.me/katzeminer_chat) · Contact: [miner@katze.team](mailto:miner@katze.team), Telegram [@katzeminer](https://t.me/katzeminer) · Early beta bugs: [Issues](https://github.com/katzeminer/katzeminer-earlybeta/issues)

<p align="center"><sub>Mining costs electricity. We promise cats, not profit.</sub></p>
