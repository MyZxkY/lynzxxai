# LYNZZX AI

**LYNZZX AI** is a single browser workspace for Google Colab. It combines:

- [Magpie](https://github.com/yetone/magpie) as the model/provider gateway, account pool, routing groups and fallback layer.
- [OpenMausBot](https://github.com/milind-soni/OpenMausBot) as the browser chat UI and multi-agent harness.

## Run it in Google Colab

1. Open **[LYNZZX_AI_Colab.ipynb](./LYNZZX_AI_Colab.ipynb)** in GitHub and choose **Open in Colab**, or download the notebook and upload it to Google Colab.
2. Run the notebook cells from top to bottom and allow Google Drive access.
3. Open the LYNZZX AI URL printed by OpenMausBot and complete its pairing step.
4. Open the Magpie Web link printed by the notebook. Add your provider accounts/API keys and check the models you want to use.
5. In OpenMausBot, open **Settings → AI → Providers** and add an OpenAI-compatible provider:
   - Name: `Magpie (LYNZZX)`
   - Base URL: `http://127.0.0.1:3425/v1`
   - API key: `magpie`
6. Select a Magpie model for your agent and start chatting.

The notebook builds the upstream projects from source and stores OpenMausBot data and Magpie configuration/data in `Google Drive/MyDrive/LYNZZX_AI`.

## Runtime and security notes

- Keep the Colab runtime connected while using LYNZZX AI. Colab is not a 24/7 host; stopping the runtime stops the services.
- OpenMausBot stays on loopback and is exposed through Colab's authenticated port proxy. A one-time owner pairing code is minted locally. Do not share the proxy URL or pairing code.
- Magpie Web is exposed through the authenticated Colab port proxy. Do not share that link; it can manage provider credentials.
- Desktop-only features and host-computer control are not available merely by running the headless services in Colab. Browser/computer tools depend on the upstream server support and Colab runtime constraints.
- This repository integrates upstream projects; it is not an official release of either.
- Magpie is MIT licensed. OpenMausBot's open-source core is Apache-2.0; some enterprise features are separately licensed. Preserve upstream license and attribution notices.

## Upstream projects

- https://github.com/yetone/magpie
- https://github.com/milind-soni/OpenMausBot
