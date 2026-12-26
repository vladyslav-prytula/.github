# Shared files for my repositories

Some files are the same in every project: how to report a problem, how to help, how to behave. GitHub looks for them in the repository itself first. If one is missing there, it shows the file from here.

I'm [Vladyslav Prytula](https://vladyslav-prytula.github.io/), a product engineer and React Native developer in Bratislava. This repository holds only these files. What I built is on [my GitHub profile](https://github.com/vladyslav-prytula).

## What is here

| File | What it says |
| --- | --- |
| [SECURITY.md](SECURITY.md) | How to report a security problem in private, and when you may publish it |
| [CONTRIBUTING.md](CONTRIBUTING.md) | What to do about a bug, a small fix or a larger change |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | How people treat each other here |
| [Issue form](.github/ISSUE_TEMPLATE/something-wrong.md) | The questions a new issue asks |
| [Pull request form](.github/PULL_REQUEST_TEMPLATE.md) | What a pull request should tell |

A license is not shared this way. Every repository needs its own `LICENSE` file.

## How a repository gets its own version

There is nothing to install. Run this in the folder of the repository, and it copies one file:

```sh
mkdir -p .github
curl -fsSLo .github/SECURITY.md https://raw.githubusercontent.com/vladyslav-prytula/.github/main/SECURITY.md
```

Then add what is special about the project, for example which versions get fixes, and commit the file. From then on GitHub shows that version and no longer the shared one. To go back to the shared file, delete the copy.

The issue form works a little differently: as soon as a repository has its own folder `.github/ISSUE_TEMPLATE`, GitHub takes no issue form from here.

## Which repositories use it

A new repository uses these files from its first day. The older ones have their own versions, because each of them needs a line or two more:

- [vladyslav-prytula](https://github.com/vladyslav-prytula/vladyslav-prytula): my profile
- [vladyslav-prytula.github.io](https://github.com/vladyslav-prytula/vladyslav-prytula.github.io): my website
- [tronergy-energy-price](https://github.com/vladyslav-prytula/tronergy-energy-price): what a transfer of digital dollars costs right now
- [when-to-buy-nothing](https://github.com/vladyslav-prytula/when-to-buy-nothing): a test of seven AI models with ten payment decisions
- [turbo-starter](https://github.com/vladyslav-prytula/turbo-starter): a starter for TypeScript projects with several packages
- [weather-agent](https://github.com/vladyslav-prytula/weather-agent): a finished learning project
- [tronergy-node-sdk](https://github.com/vladyslav-prytula/tronergy-node-sdk): a deprecated client, replaced by the npm package tronergy

## Contributing

A mistake in one of these files is worth an issue. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). The code of conduct is the [Contributor Covenant](https://www.contributor-covenant.org/), version 2.1.
