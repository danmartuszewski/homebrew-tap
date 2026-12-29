<h1 align="center">Homebrew Tap</h1>

<p align="center">
  Small, keyboard-friendly tools by <a href="https://github.com/danmartuszewski">@danmartuszewski</a>.
</p>

## Applications

<table>
  <tr>
    <td align="center" width="120">
      <a href="https://github.com/danmartuszewski/tabnax"><img src="assets/tabnax.png" width="72" alt="Tabnax icon"></a>
    </td>
    <td>
      <h3><a href="https://github.com/danmartuszewski/tabnax">Tabnax</a></h3>
      <p>Keyboard-driven switcher for windows, browser tabs and apps.</p>
      <p><code>brew install danmartuszewski/tap/tabnax</code></p>
      <p><sub>macOS 15 Sequoia or later · Apple silicon</sub></p>
    </td>
  </tr>
  <tr>
    <td align="center" width="120">
      <a href="https://github.com/danmartuszewski/hop"><img src="assets/hop.png" width="72" alt="hop icon"></a>
    </td>
    <td>
      <h3><a href="https://github.com/danmartuszewski/hop">hop</a></h3>
      <p>Fast, elegant SSH connection manager with a TUI dashboard and MCP server.</p>
      <p><code>brew install danmartuszewski/tap/hop</code></p>
      <p><sub>macOS and Linux · Apple silicon/ARM and Intel</sub></p>
    </td>
  </tr>
  <tr>
    <td align="center" width="120">
      <a href="https://github.com/danmartuszewski/export-key"><img src="assets/export-key.png" width="72" alt="export-key icon"></a>
    </td>
    <td>
      <h3><a href="https://github.com/danmartuszewski/export-key">export-key</a></h3>
      <p>Export API keys from 1Password or dotenv as environment variables.</p>
      <p><code>brew install danmartuszewski/tap/export-key</code></p>
      <p><sub>macOS and Linux · Apple silicon/ARM and Intel</sub></p>
    </td>
  </tr>
</table>

## Usage

The install commands above work on their own. To use short names instead, add the tap first:

```bash
brew tap danmartuszewski/tap
brew install --cask tabnax
```

Update an installed app with:

```bash
brew upgrade --cask tabnax
```

> [!NOTE]
> Tabnax is signed with the project's own certificate, not notarized by Apple. The cask clears the download quarantine so the app opens normally.
