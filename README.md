# claude-99

A fork of [ThePrimeagen/99](https://github.com/ThePrimeagen/99) with modifications for Claude Code integration.

## Changes from upstream

- **Stdin-based prompts**: Prompts are passed via stdin instead of CLI arguments, avoiding shell argument length limits
- **Context limiting**: File context is limited to ~200 lines around the selection to reduce token usage on large files
- **Claude Code permissions**: Uses `--permission-mode dontAsk` with explicit Write tool permission

## Installation

Using Lazy:

```lua
{
    "senorale/claude-99",
    config = function()
        local _99 = require("99")
        local Providers = require("99.providers")

        local cwd = vim.uv.cwd()
        local basename = vim.fs.basename(cwd)

        _99.setup({
            provider = Providers.ClaudeCodeProvider,
            model = "claude-opus-4-5-20251101",

            logger = {
                level = _99.DEBUG,
                path = "/tmp/" .. basename .. ".99.debug",
                print_on_error = true,
            },

            md_files = {
                "AGENT.md",
            },
        })

        -- Visual selection (no prompt)
        vim.keymap.set("v", "<leader>av", function()
            _99.visual()
        end, { desc = "99: Visual (no prompt)" })

        -- Visual selection with prompt
        vim.keymap.set("v", "<leader>ap", function()
            _99.visual_prompt()
        end, { desc = "99: Visual with prompt" })

        -- Stop all requests
        vim.keymap.set("n", "<leader>as", function()
            _99.stop_all_requests()
        end, { desc = "99: Stop all requests" })
    end,
},
```

## Requirements

- [Claude Code CLI](https://github.com/anthropics/claude-code) installed and configured

## Usage

1. Select code in visual mode
2. `<leader>ap` - prompt for instructions, then replace selection with Claude's response
3. `<leader>av` - replace selection directly (use comments in selection as instructions)

## AGENT.md

Create an `AGENT.md` file in your project root with coding guidelines. It will be automatically included in prompts when editing files under that directory.

**Tip for large codebases with many contributors:** If you can't commit `AGENT.md` to the repo, place it in a parent directory outside the git root. The plugin crawls up from the current file looking for `AGENT.md`, so if you open nvim from that parent directory, it will always find it:

```
~/work/
├── AGENT.md        # Your guidelines (not in the repo)
└── large-project/  # Git repo
    └── src/
```

Open nvim from `~/work/` and `AGENT.md` will be included for all files in `large-project/`.

## Credits

Original plugin by [ThePrimeagen](https://github.com/ThePrimeagen/99)
