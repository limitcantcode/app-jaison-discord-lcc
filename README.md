## About The Project

Discord Bot app plugin for [Project J.A.I.son](https://github.com/limitcantcode/jaison-core). Can text and chat in voice call.

### Installation

This project was tested on Python 3.12

1. Create and activate your virtual environment using `conda` or `venv`. Example:
    ```
    conda create -n jaison-discord python=3.12 pip=25.3 -y
    conda activate jaison-discord
    ```

2. Install dependencies `pip install -r requirements.txt`
3. Setup [Discord bot](https://discord.com/developers/applications) by creatying a new application and giving it a name and icon.
   1. Under Bot settings, enable Presence Intent, Server Members Intent, and Message Content Intent.
   2. You can use the Bot Permissions tool to generate a "Permissions Integer" that will be used later. To give your bot Administrator privileges (recommended), this integer is `8`.
   3. Now it's time to invite your bot to your server. Use the following template and fill in the required fields:
        ```
        https://discord.com/oauth2/authorize?client_id={CLIENT_ID}&scope=bot&permissions={PERMISSIONS_INTEGER}
        ```
        You can find your bot's client ID under the OAuth2 menu.
4. Setup `.env` file following `.env-template`.
   1. You can find your Discord Bot token after creating a bot as shown below:

        <img src="./assets/discord_1.png" alt="discord bot token location" height="200"/>
    2. To get Discord server and channel IDs, Developer Mode **must** be enabled in Discord settings (see screenshot). Then, right-click your server/channel and click "Copy Server/Channel ID."

        <img src="./assets/discord_2.png" alt="discord bot token location" height="100"/>

5. Setup `config.yaml` to where [jaison-core](https://github.com/limitcantcode/jaison-core) is running.
   1. `jaison-api-endpoint` should start with `http(s)://` and `jaison-ws-endpoint` with `ws://`. If not on Windows, add the filepath to [libopus](https://github.com/shardlab/discordrb/wiki/Installing-libopus) in `config.yaml`.
   2. `idle-interval` specifies the number of seconds of continuous silence required before the bot automatically initiates a response or "breaks the silence."
   3. `prefer-voice-response` enables 'Text-to-Voice' mode. If true, the bot prioritizes speaking in VC over typing in chat when responding to text messages.

## Usage

After setting things up, you can simply run `python ./src/main.py`

For runtime options, run `python ./src/main.py --help`

Texting works like texting a friend. As long as the bot can see the channel, they will respond. `prefer-voice-response` determines whether they respond via text or voice.

Have the bot join the channel using `/join_vc`. Have them leave using `/leave_vc`. Talking is also like talking to a friend. No need to time recordings, just talk and wait. Bot will always response to voice input via voice.

## Contributing

Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE.txt` for more information.

## Contact

Project J.A.I.son: https://github.com/limitcantcode/jaison-core

Join the community Discord: https://discord.gg/Z8yyEzHsYM
