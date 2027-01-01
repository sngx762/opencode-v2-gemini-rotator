# opencode-v2-gemini-rotator

[Русский](./README.ru.md) · [npm](https://www.npmjs.com/package/opencode-v2-gemini-rotator)

Google API key rotation plugin for OpenCode. It switches to an available Gemini API key on rate-limit, quota, service-unavailable, and recognized invalid-key errors, then lets OpenCode retry the request.

## Why v2?

The v1 rotator stopped working when OpenCode moved to a new server plugin API. V2 rewrites key selection and cooldowns around OpenCode's native `http.request`, `http.response`, and `retry` hooks. For example, an HTTP 429 cools down the current key and lets OpenCode retry with the next available key. If every usable key is cooling down, the plugin waits for the earliest one.

## Install

Add the package to the `plugins` array in your OpenCode `opencode.json` (usually `~/.config/opencode/opencode.json`). Keep any existing entries.

```json
{
  "plugins": ["opencode-v2-gemini-rotator@2.0.0"]
}
```

If you're upgrading from v1, remove the v1 config entry and any v1 files that OpenCode discovers automatically. Restart OpenCode after changing the config.

For a single-file install on Linux or macOS, run:

```bash
git clone --branch v2.0.0 --depth 1 https://github.com/sngx762/opencode-v2-gemini-rotator.git
cd opencode-v2-gemini-rotator
PLUGIN_DIR="${XDG_CONFIG_HOME:-$HOME/.config}/opencode/plugins/gemini-rotator"
mkdir -p "$PLUGIN_DIR"
cp index.ts LICENSE "$PLUGIN_DIR/"
```

For a project-local install, copy the same files to `.opencode/plugins/gemini-rotator/` in the project root. Choose one installation method.

## Usage

Set a comma-separated pool of 1 to 256 Gemini API keys. Set `GOOGLE_GENERATIVE_AI_API_KEY` to activate the Google provider, or connect the provider through OpenCode's `/connect` command. Keep API keys out of version control.

```bash
export GEMINI_API_KEYS='YOUR_GOOGLE_KEY_1,YOUR_GOOGLE_KEY_2'
export GOOGLE_GENERATIVE_AI_API_KEY='YOUR_GOOGLE_KEY_1'
export OPENCODE_GEMINI_DEBUG=1

opencode --standalone models
opencode --standalone run --model google/gemini-flash-latest "Say hello"
```

If `google/gemini-flash-latest` is unavailable, choose another Google Gemini model from the list. For the managed service, set these variables with `opencode service set env NAME VALUE` and start the service before running a request.

Example debug output when the first key receives HTTP 429 (timestamps omitted):

```text
request: key #1/2
response: HTTP 429; key #1/2; cooldown 60000ms
retry: wait 0ms
request: key #2/2
```

The log is written to `gemini-rotator-debug.log` in the system temporary directory. Entries identify keys by index and omit credential values.

## Compatibility

- **OpenCode:** V2 server plugin API. Tested by the maintainer on OpenCode 2.2.0. OpenCode V1 is incompatible.
- **Google Gemini API:** Requests to `https://generativelanguage.googleapis.com`. Vertex AI and custom endpoints are outside the supported scope.
- **Google quotas:** Keys from the same Google Cloud project share its rate limits. [Gemini API rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)

See the [documentation site](https://sngx762.github.io/opencode-v2-gemini-rotator/) and [detailed configuration guide](./README.en.md) for more options.

## Roadmap

- [ ] [Run key-rotation tests in GitHub Actions](https://github.com/sngx762/opencode-v2-gemini-rotator/issues/6)
- [ ] [Add capped exponential backoff for repeated HTTP 429 errors](https://github.com/sngx762/opencode-v2-gemini-rotator/issues/7)
- [ ] [Expand project and managed-service configuration examples](https://github.com/sngx762/opencode-v2-gemini-rotator/issues/8)
- [ ] Evaluate support for additional providers

## License

[MIT](./LICENSE)
