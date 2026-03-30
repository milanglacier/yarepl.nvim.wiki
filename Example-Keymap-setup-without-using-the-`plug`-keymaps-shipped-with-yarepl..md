The `run_cmd_with_count` function ensures that any numeric prefix given to a keybinding, such as `3<LocalLeader>rs`, `2<LocalLeader>s`, and `5<Leader>cr`, is passed to the corresponding command.

For instance, `2Yarepl start aichat` is equivalent to `2<Leader>cs`, and `3Yarepl send_operator` is equivalent to `3<LocalLeader>s`.

The `partial_cmd_with_count_expr` is required to bind `Yarepl exec` while respecting the count value.


```lua
-- The `run_cmd_with_count` function enables a user to execute a command with
-- count values in keymaps. This is particularly useful for `yarepl.nvim`,
-- which heavily uses count values as the identifier for REPL IDs.
local function run_cmd_with_count(cmd)
    return function()
        vim.cmd(string.format('%d%s', vim.v.count, cmd))
    end
end

-- The `partial_cmd_with_count_expr` function enables users to enter partially
-- complete commands with a count value, and specify where the cursor should be
-- placed. This function is mainly designed to bind `Yarepl exec` command into a
-- keymap.
local function partial_cmd_with_count_expr(cmd)
    return function()
        -- <C-U> is equivalent to \21, we want to clear the range before next input
        -- to ensure the count is recognized correctly.
        return ':\21' .. vim.v.count .. cmd
    end
end

local keymap = vim.api.nvim_set_keymap
local bufmap = vim.api.nvim_buf_set_keymap
local autocmd = vim.api.nvim_create_autocmd

-- <Leader>cs will be equivalent to `Yarepl start aichat`
-- 2<Leader>cs will be equivalent to `2Yarepl start aichat`, etc.
keymap('n', '<Leader>cs', '', {
    callback = run_cmd_with_count 'Yarepl start aichat',
    desc = 'Start an Aichat REPL',
})
-- <Leader>cf will be equivalent to `Yarepl focus aichat`
-- 2<Leader>cf will be equivalent to `2Yarepl focus aichat`, etc.
keymap('n', '<Leader>cf', '', {
    callback = run_cmd_with_count 'Yarepl focus aichat',
    desc = 'Focus on Aichat REPL',
})
keymap('n', '<Leader>ch', '', {
    callback = run_cmd_with_count 'Yarepl hide aichat',
    desc = 'Hide Aichat REPL',
})
keymap('v', '<Leader>cr', '', {
    callback = run_cmd_with_count 'Yarepl send_visual aichat',
    desc = 'Send visual region to Aichat',
})
keymap('n', '<Leader>crr', '', {
    callback = run_cmd_with_count 'Yarepl send_line aichat',
    desc = 'Send current line to Aichat',
})
-- `<Leader>crap` will send a paragraph to the first aichat REPL.
-- `2<Leader>crap` will send a paragraph to the second aichat REPL. Note that
-- `ap` is just an example and can be replaced with any text object or motion.
keymap('n', '<Leader>cr', '', {
    callback = run_cmd_with_count 'Yarepl send_operator aichat',
    desc = 'Operator to Send text to Aichat',
})
keymap('n', '<Leader>cq', '', {
    callback = run_cmd_with_count 'Yarepl close aichat',
    desc = 'Quit Aichat',
})
keymap('n', '<Leader>cc', '<CMD>Yarepl cleanup<CR>', {
    desc = 'Clear aichat REPLs.',
})

-- Example usage: type `<Leader>ce How to get current win id in neovim?` literally:
-- This keymap executes a command in `aichat` with the specified count value.
keymap('n', '<Leader>ce', '', {
    callback = partial_cmd_with_count_expr 'Yarepl exec $aichat ',
    desc = 'Execute command in aichat',
    expr = true,
})

local ft_to_repl = {
    r = 'radian',
    rmd = 'radian',
    quarto = 'radian',
    markdown = 'radian',
    ['markdown.pandoc'] = 'radian',
    python = 'ipython',
    sh = 'bash',
    REPL = '',
}

autocmd('FileType', {
    pattern = { 'quarto', 'markdown', 'markdown.pandoc', 'rmd', 'python', 'sh', 'REPL' },
    desc = 'set up REPL keymap',
    callback = function()
        local repl = ft_to_repl[vim.bo.filetype]
        bufmap(0, 'n', '<LocalLeader>rs', '', {
            callback = run_cmd_with_count('Yarepl start ' .. repl),
            desc = 'Start an REPL',
        })
        bufmap(0, 'n', '<LocalLeader>rf', '', {
            callback = run_cmd_with_count 'Yarepl focus',
            desc = 'Focus on REPL',
        })
        bufmap(0, 'n', '<LocalLeader>rv', '<CMD>Telescope yarepl_show<CR>', {
            desc = 'View REPLs in telescope',
        })
        bufmap(0, 'n', '<LocalLeader>rh', '', {
            callback = run_cmd_with_count 'Yarepl hide',
            desc = 'Hide REPL',
        })
        bufmap(0, 'v', '<LocalLeader>s', '', {
            callback = run_cmd_with_count 'Yarepl send_visual',
            desc = 'Send visual region to REPL',
        })
        bufmap(0, 'n', '<LocalLeader>ss', '', {
            callback = run_cmd_with_count 'Yarepl send_line',
            desc = 'Send current line to REPL',
        })
        -- `<LocalLeader>sap` will send the current paragraph to the
        -- buffer-attached REPL, or REPL 1 if there is no REPL attached.
        -- `2<Leader>sap` will send the paragraph to REPL 2. Note that `ap` is
        -- just an example and can be replaced with any text object or motion.
        bufmap(0, 'n', '<LocalLeader>s', '', {
            callback = run_cmd_with_count 'Yarepl send_operator',
            desc = 'Operator to send to REPL',
        })
        bufmap(0, 'n', '<LocalLeader>rq', '', {
            callback = run_cmd_with_count 'Yarepl close',
            desc = 'Quit REPL',
        })
        bufmap(0, 'n', '<LocalLeader>rc', '<CMD>Yarepl cleanup<CR>', {
            desc = 'Clear REPLs.',
        })
        bufmap(0, 'n', '<LocalLeader>rS', '<CMD>Yarepl swap<CR>', {
            desc = 'Swap REPLs.',
        })
        bufmap(0, 'n', '<LocalLeader>r?', '', {
            callback = run_cmd_with_count 'Yarepl start',
            desc = 'Start an REPL from available REPL metas',
        })
        bufmap(0, 'n', '<LocalLeader>ra', '<CMD>Yarepl attach_buffer<CR>', {
            desc = 'Attach current buffer to a REPL',
        })
        bufmap(0, 'n', '<LocalLeader>rd', '<CMD>Yarepl detach_buffer<CR>', {
            desc = 'Detach current buffer to any REPL',
        })
        -- Example usage: type `3<LocalLeader>re df.describe()` literally:
        -- This keymap executes the specified command in REPL 3.
        bufmap(0, 'n', '<LocalLeader>re', '', {
            callback = partial_cmd_with_count_expr 'Yarepl exec ',
            desc = 'Execute command in REPL',
            expr = true,
        })
    end,
})
```
