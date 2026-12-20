<html>
<body>
<!--StartFragment--><div class="epitaxy-document-chunk" data-tail="block" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; margin-block-start: 0px; color: rgba(255, 255, 255, 0.93); font-family: anthropic-serif, &quot;Anthropic Serif Fallback Georgia&quot;, &quot;Anthropic Serif Fallback Times&quot;, &quot;Anthropic Serif Fallback DejaVu&quot;, &quot;Anthropic Serif Fallback Noto&quot;, Georgia, &quot;Arial Hebrew&quot;, &quot;Noto Sans Hebrew&quot;, &quot;Anthropic Arabic Fallback&quot;, &quot;Anthropic Hebrew Fallback&quot;, &quot;Times New Roman&quot;, Times, &quot;Anthropic Ratio Fallback&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, &quot;PingFang TC&quot;, &quot;Microsoft JhengHei&quot;, &quot;Noto Sans CJK TC&quot;, &quot;Hiragino Sans&quot;, &quot;Yu Gothic&quot;, Meiryo, &quot;Noto Sans CJK JP&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Malgun Gothic&quot;, &quot;Noto Sans CJK KR&quot;, &quot;Kohinoor Devanagari&quot;, &quot;Kohinoor Bangla&quot;, &quot;Kohinoor Telugu&quot;, &quot;Tamil Sangam MN&quot;, &quot;Kohinoor Gujarati&quot;, &quot;Malayalam Sangam MN&quot;, &quot;Nirmala UI&quot;, &quot;Noto Sans Devanagari UI&quot;, &quot;Noto Sans Devanagari&quot;, &quot;Noto Sans Bengali UI&quot;, &quot;Noto Sans Bengali&quot;, &quot;Noto Sans Telugu UI&quot;, &quot;Noto Sans Telugu&quot;, &quot;Noto Sans Tamil UI&quot;, &quot;Noto Sans Tamil&quot;, &quot;Noto Sans Gujarati UI&quot;, &quot;Noto Sans Gujarati&quot;, &quot;Noto Sans Kannada UI&quot;, &quot;Noto Sans Kannada&quot;, &quot;Noto Sans Malayalam UI&quot;, &quot;Noto Sans Malayalam&quot;, Thonburi, &quot;Leelawadee UI&quot;, &quot;Noto Sans Thai UI&quot;, &quot;Noto Sans Thai&quot;, Kefa, Ebrima, &quot;Noto Sans Ethiopic&quot;, &quot;Abyssinica SIL&quot;, serif, ui-serif, Georgia, &quot;Times New Roman&quot;, serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(25, 25, 25); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p dir="ltr" data-ck-s="0" data-ck-e="79" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; text-wrap: pretty; margin-block: 0px; padding-inline: 0px; unicode-bidi: plaintext;"><em style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; font-style: italic; margin-block-start: 0px;">eGNnet technical documentation: architecture, tech stack and code repository.</em></p><h1 dir="ltr" data-ck-s="81" data-ck-e="95" id="user-content-architecture" class="epitaxy-document-heading" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; font-size: 26.25px; font-weight: 600; text-wrap: balance; padding-inline: 0px; --_prose-role: 520; --_prose-held: &quot;wght&quot; calc(520 + 0 * 600),; --_prose-head-axis: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480,; --_prose-head-weight: max(520, 600); --_prose-code-axes: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480, &quot;GRAD&quot; 0; --cds-font-axis-wght: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480,; font-variation-settings: &quot;GRAD&quot; 0, &quot;wght&quot; 480; font-family: anthropic-serif, &quot;Anthropic Serif Fallback Georgia&quot;, &quot;Anthropic Serif Fallback Times&quot;, &quot;Anthropic Serif Fallback DejaVu&quot;, &quot;Anthropic Serif Fallback Noto&quot;, Georgia, &quot;Arial Hebrew&quot;, &quot;Noto Sans Hebrew&quot;, &quot;Anthropic Arabic Fallback&quot;, &quot;Anthropic Hebrew Fallback&quot;, &quot;Times New Roman&quot;, Times, &quot;Anthropic Ratio Fallback&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, &quot;PingFang TC&quot;, &quot;Microsoft JhengHei&quot;, &quot;Noto Sans CJK TC&quot;, &quot;Hiragino Sans&quot;, &quot;Yu Gothic&quot;, Meiryo, &quot;Noto Sans CJK JP&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Malgun Gothic&quot;, &quot;Noto Sans CJK KR&quot;, &quot;Kohinoor Devanagari&quot;, &quot;Kohinoor Bangla&quot;, &quot;Kohinoor Telugu&quot;, &quot;Tamil Sangam MN&quot;, &quot;Kohinoor Gujarati&quot;, &quot;Malayalam Sangam MN&quot;, &quot;Nirmala UI&quot;, &quot;Noto Sans Devanagari UI&quot;, &quot;Noto Sans Devanagari&quot;, &quot;Noto Sans Bengali UI&quot;, &quot;Noto Sans Bengali&quot;, &quot;Noto Sans Telugu UI&quot;, &quot;Noto Sans Telugu&quot;, &quot;Noto Sans Tamil UI&quot;, &quot;Noto Sans Tamil&quot;, &quot;Noto Sans Gujarati UI&quot;, &quot;Noto Sans Gujarati&quot;, &quot;Noto Sans Kannada UI&quot;, &quot;Noto Sans Kannada&quot;, &quot;Noto Sans Malayalam UI&quot;, &quot;Noto Sans Malayalam&quot;, Thonburi, &quot;Leelawadee UI&quot;, &quot;Noto Sans Thai UI&quot;, &quot;Noto Sans Thai&quot;, Kefa, Ebrima, &quot;Noto Sans Ethiopic&quot;, &quot;Abyssinica SIL&quot;, serif, ui-serif, Georgia, &quot;Times New Roman&quot;, serif; margin-block: 45px 0px; --_prose-h-space: 3; line-height: 1.25; unicode-bidi: plaintext;">Architecture</h1><hr style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px; margin: 0px; padding: 0px; height: 0px; color: inherit; margin-block: 30px 0px; border-block-start: 1px solid color(srgb 1 1 1 / 0.1); margin-inline: 0.375em;"><h2 dir="ltr" data-ck-s="104" data-ck-e="124" id="user-content-1-what-egnnet-is" class="epitaxy-document-heading" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; font-size: 20.625px; font-weight: 600; text-wrap: balance; padding-inline: 0px; --_prose-role: 520; --_prose-held: &quot;wght&quot; calc(520 + 0 * 600),; --_prose-head-axis: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480,; --_prose-head-weight: max(520, 600); --_prose-code-axes: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480, &quot;GRAD&quot; 0; --cds-font-axis-wght: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480,; font-variation-settings: &quot;GRAD&quot; 0, &quot;wght&quot; 480; font-family: anthropic-serif, &quot;Anthropic Serif Fallback Georgia&quot;, &quot;Anthropic Serif Fallback Times&quot;, &quot;Anthropic Serif Fallback DejaVu&quot;, &quot;Anthropic Serif Fallback Noto&quot;, Georgia, &quot;Arial Hebrew&quot;, &quot;Noto Sans Hebrew&quot;, &quot;Anthropic Arabic Fallback&quot;, &quot;Anthropic Hebrew Fallback&quot;, &quot;Times New Roman&quot;, Times, &quot;Anthropic Ratio Fallback&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, &quot;PingFang TC&quot;, &quot;Microsoft JhengHei&quot;, &quot;Noto Sans CJK TC&quot;, &quot;Hiragino Sans&quot;, &quot;Yu Gothic&quot;, Meiryo, &quot;Noto Sans CJK JP&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Malgun Gothic&quot;, &quot;Noto Sans CJK KR&quot;, &quot;Kohinoor Devanagari&quot;, &quot;Kohinoor Bangla&quot;, &quot;Kohinoor Telugu&quot;, &quot;Tamil Sangam MN&quot;, &quot;Kohinoor Gujarati&quot;, &quot;Malayalam Sangam MN&quot;, &quot;Nirmala UI&quot;, &quot;Noto Sans Devanagari UI&quot;, &quot;Noto Sans Devanagari&quot;, &quot;Noto Sans Bengali UI&quot;, &quot;Noto Sans Bengali&quot;, &quot;Noto Sans Telugu UI&quot;, &quot;Noto Sans Telugu&quot;, &quot;Noto Sans Tamil UI&quot;, &quot;Noto Sans Tamil&quot;, &quot;Noto Sans Gujarati UI&quot;, &quot;Noto Sans Gujarati&quot;, &quot;Noto Sans Kannada UI&quot;, &quot;Noto Sans Kannada&quot;, &quot;Noto Sans Malayalam UI&quot;, &quot;Noto Sans Malayalam&quot;, Thonburi, &quot;Leelawadee UI&quot;, &quot;Noto Sans Thai UI&quot;, &quot;Noto Sans Thai&quot;, Kefa, Ebrima, &quot;Noto Sans Ethiopic&quot;, &quot;Abyssinica SIL&quot;, serif, ui-serif, Georgia, &quot;Times New Roman&quot;, serif; margin-block: 37.5px 0px; --_prose-h-space: 2.5; line-height: 1.25; unicode-bidi: plaintext;">1. What eGNnet is</h2><p dir="ltr" data-ck-s="126" data-ck-e="539" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; text-wrap: pretty; margin-block: 10.005px 0px; padding-inline: 0px; unicode-bidi: plaintext;">eGNnet is a household records system for a Sri Lankan <strong style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; font-weight: 600; --cds-font-axis-wght: &quot;wght&quot; 580, &quot;wght&quot; 540,; font-variation-settings: &quot;GRAD&quot; 0, &quot;wght&quot; 540; --_prose-bold-held: &quot;wght&quot; 580, &quot;wght&quot; 540,; --cds-font-axis-wght-bold: &quot;wght&quot; 580, &quot;wght&quot; 540,; --_prose-code-axes: &quot;wght&quot; 580, &quot;wght&quot; 540, &quot;GRAD&quot; 0; margin-block-start: 0px;">Grama Niladhari (GN) division</strong>. One household form becomes one <code dir="ltr" data-epitaxy-inline-code="" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid rgba(255, 255, 255, 0.04); margin: 0px; padding: 1px 4px; font-family: anthropic-mono, ui-monospace, monospace, &quot;SF Mono&quot;, ui-monospace, Menlo, Consolas, monospace; font-feature-settings: &quot;calt&quot; 0, &quot;liga&quot; 0; font-variation-settings: normal; font-size: 0.9em; color: oklab(0.999994 0.0000455678 0.0000200868 / 0.929412); background: rgba(255, 255, 255, 0.075); white-space: pre-wrap; overflow-wrap: break-word; border-radius: 4px; line-height: 1; font-variant-ligatures: none;">household</code> record with its housing, members, welfare, land, assets and economy. On top of the household records it keeps the GN office's own registers: office inventory, work diary, work transfers, officer handovers and the register of documents (certificates, applications) issued to people.</p><p dir="ltr" data-ck-s="541" data-ck-e="663" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; text-wrap: pretty; margin-block: 15px 0px; padding-inline: 0px; unicode-bidi: plaintext;">It is a <strong style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; font-weight: 600; --cds-font-axis-wght: &quot;wght&quot; 580, &quot;wght&quot; 540,; font-variation-settings: &quot;GRAD&quot; 0, &quot;wght&quot; 540; --_prose-bold-held: &quot;wght&quot; 580, &quot;wght&quot; 540,; --cds-font-axis-wght-bold: &quot;wght&quot; 580, &quot;wght&quot; 540,; --_prose-code-axes: &quot;wght&quot; 580, &quot;wght&quot; 540, &quot;GRAD&quot; 0; margin-block-start: 0px;">local desktop application</strong>, used by one officer at a time on one PC (a handover adds the next officer's login):</p><ul dir="ltr" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; list-style: disc; margin-block: 15px 0px; padding-inline: 2em 0px;"><li data-ck-s="665" data-ck-e="754" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; --cds-assistant-message-text-inset: 0px; --cds-assistant-message-text-stop: 0px; margin-block: 0px; padding-inline-start: 0.5em; text-wrap: pretty; unicode-bidi: isolate; text-align: inherit;">one self-contained executable (<code dir="ltr" data-epitaxy-inline-code="" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid rgba(255, 255, 255, 0.04); margin: 0px; padding: 1px 4px; font-family: anthropic-mono, ui-monospace, monospace, &quot;SF Mono&quot;, ui-monospace, Menlo, Consolas, monospace; font-feature-settings: &quot;calt&quot; 0, &quot;liga&quot; 0; font-variation-settings: normal; font-size: 0.9em; color: oklab(0.999994 0.0000455678 0.0000200868 / 0.929412); background: rgba(255, 255, 255, 0.075); white-space: pre-wrap; overflow-wrap: break-word; border-radius: 4px; line-height: 1; margin-block-start: 0px; font-variant-ligatures: none;">eGNnet.exe</code> on Windows, <code dir="ltr" data-epitaxy-inline-code="" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid rgba(255, 255, 255, 0.04); margin: 0px; padding: 1px 4px; font-family: anthropic-mono, ui-monospace, monospace, &quot;SF Mono&quot;, ui-monospace, Menlo, Consolas, monospace; font-feature-settings: &quot;calt&quot; 0, &quot;liga&quot; 0; font-variation-settings: normal; font-size: 0.9em; color: oklab(0.999994 0.0000455678 0.0000200868 / 0.929412); background: rgba(255, 255, 255, 0.075); white-space: pre-wrap; overflow-wrap: break-word; border-radius: 4px; line-height: 1; font-variant-ligatures: none;">egnnet-linux-amd64</code> on Linux);</li><li data-ck-s="755" data-ck-e="813" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; --cds-assistant-message-text-inset: 0px; --cds-assistant-message-text-stop: 0px; margin-block: 4.995px 0px; padding-inline-start: 0.5em; text-wrap: pretty; unicode-bidi: isolate; text-align: inherit;">an embedded web server that only listens on <code dir="ltr" data-epitaxy-inline-code="" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid rgba(255, 255, 255, 0.04); margin: 0px; padding: 1px 4px; font-family: anthropic-mono, ui-monospace, monospace, &quot;SF Mono&quot;, ui-monospace, Menlo, Consolas, monospace; font-feature-settings: &quot;calt&quot; 0, &quot;liga&quot; 0; font-variation-settings: normal; font-size: 0.9em; color: oklab(0.999994 0.0000455678 0.0000200868 / 0.929412); background: rgba(255, 255, 255, 0.075); white-space: pre-wrap; overflow-wrap: break-word; border-radius: 4px; line-height: 1; margin-block-start: 0px; font-variant-ligatures: none;">127.0.0.1</code>;</li><li data-ck-s="814" data-ck-e="856" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; --cds-assistant-message-text-inset: 0px; --cds-assistant-message-text-stop: 0px; margin-block: 4.995px 0px; padding-inline-start: 0.5em; text-wrap: pretty; unicode-bidi: isolate; text-align: inherit;">an embedded SQLite database in one file;</li><li data-ck-s="857" data-ck-e="981" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; --cds-assistant-message-text-inset: 0px; --cds-assistant-message-text-stop: 0px; margin-block: 4.995px 0px; padding-inline-start: 0.5em; text-wrap: pretty; unicode-bidi: isolate; text-align: inherit;">the web UI embedded in the binary and shown in a native window (Windows, WebView2) or the default browser (Linux/macOS);</li><li data-ck-s="982" data-ck-e="1045" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; --cds-assistant-message-text-inset: 0px; --cds-assistant-message-text-stop: 0px; margin-block: 4.995px 0px; padding-inline-start: 0.5em; text-wrap: pretty; unicode-bidi: isolate; text-align: inherit;">trilingual UI and reference data: English, Sinhala and Tamil;</li><li data-ck-s="1046" data-ck-e="1194" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; --cds-assistant-message-text-inset: 0px; --cds-assistant-message-text-stop: 0px; margin-block: 4.995px 0px; padding-inline-start: 0.5em; text-wrap: pretty; unicode-bidi: isolate; text-align: inherit;">usable in <strong style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; font-weight: 600; --cds-font-axis-wght: &quot;wght&quot; 580, &quot;wght&quot; 540,; font-variation-settings: &quot;GRAD&quot; 0, &quot;wght&quot; 540; --_prose-bold-held: &quot;wght&quot; 580, &quot;wght&quot; 540,; --cds-font-axis-wght-bold: &quot;wght&quot; 580, &quot;wght&quot; 540,; --_prose-code-axes: &quot;wght&quot; 580, &quot;wght&quot; 540, &quot;GRAD&quot; 0; margin-block-start: 0px;">any</strong> GN division in the country (the full national division list ships with the app; the officer picks their division(s) at setup).</li></ul><p dir="ltr" data-ck-s="1196" data-ck-e="1400" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; text-wrap: pretty; margin-block: 30px 0px; padding-inline: 0px; unicode-bidi: plaintext;">Nothing needs to be installed beside it: no database server, no web server, no Java or .NET runtime. On Windows the only platform component used is Microsoft Edge WebView2, which is part of Windows 10/11.</p><h3 dir="ltr" data-ck-s="1402" data-ck-e="1423" id="user-content-design-principles" class="epitaxy-document-heading" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; font-size: 16.875px; font-weight: 600; text-wrap: balance; padding-inline: 0px; --_prose-role: 520; --_prose-held: &quot;wght&quot; calc(520 + 0 * 600),; --_prose-head-axis: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480,; --_prose-head-weight: max(520, 600); --_prose-code-axes: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480, &quot;GRAD&quot; 0; --cds-font-axis-wght: &quot;wght&quot; calc(520 + 0 * 600), &quot;wght&quot; 480,; font-variation-settings: &quot;GRAD&quot; 0, &quot;wght&quot; 480; font-family: anthropic-serif, &quot;Anthropic Serif Fallback Georgia&quot;, &quot;Anthropic Serif Fallback Times&quot;, &quot;Anthropic Serif Fallback DejaVu&quot;, &quot;Anthropic Serif Fallback Noto&quot;, Georgia, &quot;Arial Hebrew&quot;, &quot;Noto Sans Hebrew&quot;, &quot;Anthropic Arabic Fallback&quot;, &quot;Anthropic Hebrew Fallback&quot;, &quot;Times New Roman&quot;, Times, &quot;Anthropic Ratio Fallback&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, &quot;PingFang TC&quot;, &quot;Microsoft JhengHei&quot;, &quot;Noto Sans CJK TC&quot;, &quot;Hiragino Sans&quot;, &quot;Yu Gothic&quot;, Meiryo, &quot;Noto Sans CJK JP&quot;, &quot;Apple SD Gothic Neo&quot;, &quot;Malgun Gothic&quot;, &quot;Noto Sans CJK KR&quot;, &quot;Kohinoor Devanagari&quot;, &quot;Kohinoor Bangla&quot;, &quot;Kohinoor Telugu&quot;, &quot;Tamil Sangam MN&quot;, &quot;Kohinoor Gujarati&quot;, &quot;Malayalam Sangam MN&quot;, &quot;Nirmala UI&quot;, &quot;Noto Sans Devanagari UI&quot;, &quot;Noto Sans Devanagari&quot;, &quot;Noto Sans Bengali UI&quot;, &quot;Noto Sans Bengali&quot;, &quot;Noto Sans Telugu UI&quot;, &quot;Noto Sans Telugu&quot;, &quot;Noto Sans Tamil UI&quot;, &quot;Noto Sans Tamil&quot;, &quot;Noto Sans Gujarati UI&quot;, &quot;Noto Sans Gujarati&quot;, &quot;Noto Sans Kannada UI&quot;, &quot;Noto Sans Kannada&quot;, &quot;Noto Sans Malayalam UI&quot;, &quot;Noto Sans Malayalam&quot;, Thonburi, &quot;Leelawadee UI&quot;, &quot;Noto Sans Thai UI&quot;, &quot;Noto Sans Thai&quot;, Kefa, Ebrima, &quot;Noto Sans Ethiopic&quot;, &quot;Abyssinica SIL&quot;, serif, ui-serif, Georgia, &quot;Times New Roman&quot;, serif; margin-block: 30px 0px; --_prose-h-space: 2; line-height: 1.3; unicode-bidi: plaintext;">Design principles</h3><div class="relative prose-scroll overflow-visible" data-figure="" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; margin-block: 10.005px 0px; overflow: visible; --_prose-table-line: var(--_prose-flat) 0px; --_prose-table-corner: var(--_prose-flat) 0px; --_prose-cell-line: var(--_prose-flat) var(--cds-border-line-muted,var(--cds-border)); --_prose-cell-fill: var(--_prose-flat) none; --_prose-cell-block: var(--_prose-flat) calc(.4375em + 1px); --_prose-cell-inline: var(--_prose-flat) 0px; --_prose-cell-gap: var(--_prose-flat) 1.5em; position: relative; width: auto; max-width: none; margin-inline: -253.477px -305.477px; display: flex;"><div dir="ltr" class="epitaxy-table-scroll rounded border [&amp;&gt;table]:rounded-none [&amp;&gt;table]:border-0" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 1px solid rgba(255, 255, 255, 0.04); margin: 0px; padding: 0px; margin-block: 0px; border-radius: 8px; scrollbar-color: hsl(none 0% 100% / 0.2) hsl(none 0% 100% / 0.05); overflow: clip; width: fit-content; max-width: none; flex: 0 1 auto; min-width: 0px;">
Principle | How it shows in the code
-- | --
Zero dependencies on the officer's PC | Pure-Go build (no CGO), SQLite compiled in, UI embedded with go:embed
Offline first | Everything works with no network; the network is only used for the optional update check
Works for any division | National admin hierarchy seeded from MOHA/Survey Dept data; no division is hard-coded
Mirror the paper form | Tables follow the official GN household form section by section
Store codes, not labels | Every dropdown value is a code in lookup_option with EN/SI/TA labels
Ready for a central tier | UUID keys, created_at/updated_at/deleted_at on records, audit log
Never lose data | Soft deletes, daily zipped backups, verified in-place updates
No citizen data in logs | Operational log records actors and actions only

</div></div><p dir="ltr" data-ck-s="39291" data-ck-e="39451" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; text-wrap: pretty; margin-block: 30px 0px; padding-inline: 0px; unicode-bidi: plaintext;">A printable PDF of this page: <a href="https://github.com/thilina227/eGNnet/blob/dev/docs/guides/eGNnet-technical-documentation.pdf" target="_blank" rel="noreferrer" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; color: rgb(106, 171, 241); text-decoration-line: underline; text-decoration-thickness: 1px; text-decoration-style: inherit; text-decoration-color: color(srgb 0.415686 0.670588 0.945098 / 0.4); outline-color: rgba(0, 0, 0, 0); --_text-link-line: color-mix(in srgb, currentColor 40%, color-mix(in srgb, transparent 41.67%, transparent)); transition-property: color, text-decoration-color, box-shadow; transition-duration: 0.06s; transition-timing-function: cubic-bezier(0.165, 0.84, 0.44, 1); text-underline-offset: 3px; border-radius: 2px; margin-block-start: 0px; --cds-font-weight-os-medium: initial;"><span class="epitaxy-link-chip-words" style="box-sizing: border-box; scrollbar-width: thin; app-region: initial; border: 0px solid; margin: 0px; padding: 0px; margin-block-start: 0px;">eGNnet-technical-documentation.pdf</span></a></p></div><!--EndFragment-->
</body>
</html>eGNnet technical documentation: architecture, tech stack and code repository.

Architecture
1. What eGNnet is
eGNnet is a household records system for a Sri Lankan Grama Niladhari (GN) division. One household form becomes one household record with its housing, members, welfare, land, assets and economy. On top of the household records it keeps the GN office's own registers: office inventory, work diary, work transfers, officer handovers and the register of documents (certificates, applications) issued to people.

It is a local desktop application, used by one officer at a time on one PC (a handover adds the next officer's login):

one self-contained executable (eGNnet.exe on Windows, egnnet-linux-amd64 on Linux);
an embedded web server that only listens on 127.0.0.1;
an embedded SQLite database in one file;
the web UI embedded in the binary and shown in a native window (Windows, WebView2) or the default browser (Linux/macOS);
trilingual UI and reference data: English, Sinhala and Tamil;
usable in any GN division in the country (the full national division list ships with the app; the officer picks their division(s) at setup).
Nothing needs to be installed beside it: no database server, no web server, no Java or .NET runtime. On Windows the only platform component used is Microsoft Edge WebView2, which is part of Windows 10/11.

Design principles
Principle	How it shows in the code
Zero dependencies on the officer's PC	Pure-Go build (no CGO), SQLite compiled in, UI embedded with go:embed
Offline first	Everything works with no network; the network is only used for the optional update check
Works for any division	National admin hierarchy seeded from MOHA/Survey Dept data; no division is hard-coded
Mirror the paper form	Tables follow the official GN household form section by section
Store codes, not labels	Every dropdown value is a code in lookup_option with EN/SI/TA labels
Ready for a central tier	UUID keys, created_at/updated_at/deleted_at on records, audit log
Never lose data	Soft deletes, daily zipped backups, verified in-place updates
No citizen data in logs	Operational log records actors and actions only
2. Tech stack summary
Layer	Choice	Version (go.mod / tool)
Language (backend)	Go	1.26
HTTP server	Go standard library net/http (method + path patterns)	stdlib
Database	SQLite, embedded	modernc.org/sqlite v1.63.0 (pure Go)
Password hashing	bcrypt	golang.org/x/crypto v0.59.0
Desktop window (Windows)	Microsoft Edge WebView2 in a Win32 window	github.com/jchv/go-webview2
Win32 calls		golang.org/x/sys v0.50.0
Windows resources (icon, manifest, version)	.syso generated at build time	github.com/tc-hib/winres v0.3.1 (build tool only)
Frontend	Vanilla JavaScript SPA, HTML, CSS; no framework, no build step	—
Localisation	JSON language files (en / si / ta) + trilingual lookup table	—
Reports / PDF	Server-rendered HTML with print CSS; browser "Save as PDF"	—
Installer	Inno Setup 6	installer/eGNnet.iss
CI / CD	GitHub Actions (ubuntu-latest + windows-latest runners)	.github/workflows/
Distribution and updates	GitHub Releases + in-app updater	—
Supported targets	Windows 10/11 x64 (primary), Linux x64	—
Everything compiles into one binary with no CGO. The binary embeds the schema and seed SQL, the national division list, the GN number table, the web UI and the language files.

The reasons for each choice, and the build and release details, are in the Tech stack part of this document.

3. System context
uses
update check (optional,HTTPS)
issue report: pre-filled emailvia the officer's mail client
backup zips
future: sync
GN officer
eGNnet on the officer's PC
GitHub Releasesthilina227/eGNnet
Contributors' email group
Local / external backupfolder
Central DS / district server(not built)
eGNnet makes exactly one kind of outbound network call: the update check against the GitHub Releases API (and the download of a new build when the officer approves it). Issue reports are handed to the officer's own mail client through a mailto: link; the app never sends mail or talks to GitHub issues itself.

4. Runtime architecture
Officer's PC
eGNnet process (one Go binary)
HTTP + JSON, cookiesession
net/http server on127.0.0.1:8777
Middleware: 5xx logging,session auth
Handlers (one Go file permodule)
Embedded SPA: index.html,app.js,styles.css, i18n/*.json
Server-rendered printreports + CSV
DB layer: database/sql +modernc.org/sqlite1 connection, foreign keyson
eGNnet.db
App-data folder:photos/, documents/, logs/,backups/, WebView2/
Background jobs:backup scheduler, logretention,update checker
UI shell
Windows: Win32 window +WebView2(ui_windows.go)
Linux/macOS or -browser:default browser(ui_other.go)
4.1 Process start-up (main.go)
Parse flags: -addr (default 127.0.0.1:8777), -db, -no-open, -browser, -devtools, and the internal -update-restart.
Resolve the app-data folder (%LOCALAPPDATA%\eGNnet on Windows, ~/.egnnet on Linux, ~/Library/Application Support/eGNnet on macOS) and the database path inside it.
Single instance: claim the TCP port first. If the port is taken and GET /api/version answers, another eGNnet is already running, so the new process brings that window forward (Windows: FindWindow on the "eGNnet" window) or opens a browser tab, then exits.
Open SQLite and run migrate() (schema, column additions, seed data, data fixes; see the Database design document).
Start the operational logger (applog.go) and its daily retention sweep.
Build the Server, start the backup scheduler, start serving HTTP.
Start the update checker in the background.
Show the UI (runUI). On Windows this blocks in the Win32 message loop until the window is closed; closing the window shuts the server down and exits.
4.2 UI shell
Platform	Shell	Notes
Windows	Native Win32 window hosting WebView2 through the pure-Go jchv/go-webview2 binding	Context menu, dev tools, reload and back/forward shortcuts disabled (unless -devtools). WebView2 user data in <app-data>\WebView2. Built with -H=windowsgui, so there is no console window. Icon, DPI manifest and version info come from rsrc_windows_amd64.syso.
Windows without WebView2	Default browser	eGNnet explains, offers Microsoft's WebView2 download page and opens the browser so work is not blocked. -browser forces this mode.
Linux / macOS	Default browser	Runs until Ctrl+C / SIGTERM.
The UI is always the same local web app; the shell only decides where it is displayed.

4.3 Backend
The backend is a single Go main package. server.go registers every route on a standard http.ServeMux (Go 1.22+ method and path patterns such as GET /api/households/{id}). Each functional module lives in its own file:

File	Responsibility
main.go	Flags, app-data folder, single-instance check, start-up and shutdown, restart after update
server.go	Server struct, route table, SPA file serving, auth and logging middleware, JSON helpers
auth.go	GET /api/config, first-run setup, login/logout, /api/me, active division (workspace)
officers.go	Officer details, password change, recovery key and "Forgot password?" reset, officer handover and its printable record
restore.go	Restore from a backup zip: first-run restore on a new PC and restore from Settings
db.go	Open SQLite, migrate(), seeding, UUID generator, audit() helper
divisions_migrate.go	Versioned load of the national division list and clean-up of the v0.1 sample rows
gnnumbers.go	Sorting by traditional GN number (645, 621A, J 212)
handlers.go	Admin hierarchy, lookups, dashboard stats, household list/search/CRUD, housing upsert
members_welfare.go	Members, member flags, welfare enrolments, i18n JSON endpoint
photos.go	Member photo upload/serve/delete (files on disk)
assets.go	The 13 household child collections (land, crops, livestock, vehicles, loans...) and finance
mydivisions.go	Add/end an officer's division assignments, edit a division's GN number
filter.go	Criteria filter engine, saved filters, CSV export and printable filter report
reports.go	Printable household and division reports (server-rendered HTML)
documents.go	Document reports register, pictures, requester search, printable register
inventory.go, inventory_assets.go	Office inventory: consumable stock movements; fixed-asset units and their history
diary.go	Work diary entries
transfers.go	Transfer-of-work log
issues.go	In-app issue reports and diagnostics snapshot, email composition
applog.go, adminlog.go	Operational log (DB table + rolling JSONL file), retention, log viewer/export endpoints
backup.go, backup_handlers.go	Daily backup job, retention, manual backup, download (restore is in restore.go)
updater.go	Update check, download + checksum verification, exe swap, restart
buildinfo.go	Build-time appEnv / version / commit, GET /api/version
ui_windows.go, ui_other.go	Platform UI shells
There is no ORM. Handlers use database/sql directly, with two helpers: queryMaps (rows as []map[string]any, used for JSON responses) and placeholders(n). Inserts and updates are built from per-table whitelists of column names (householdFields, memberFields, assetCollections ...); only whitelisted keys from the JSON body reach SQL, and all values are bound as parameters.

4.4 Frontend
internal/web/ is a vanilla-JavaScript single-page app with no build step and no external CDN: index.html, one app.js, one styles.css and the three language files i18n/en.json, si.json, ta.json (469 keys each).

State and navigation: one state object holds the language, labels, lookups, the signed-in user, the officer's divisions and the current view. renderCurrent() switches between the views Dashboard, Households, Household detail, Inventory, Work diary, Work transfers, Document reports and Settings. There is no URL router; reloading returns to the dashboard.
API access: a small api(method, path, body) wrapper around fetch sends JSON and relies on the session cookie.
Rendering: views are built as template strings; every value is passed through esc() before it goes into HTML.
Localisation: t(key) reads the loaded language file. Dropdowns call options(category), which uses the lookups loaded from /api/lookups?lang=. Retired options are hidden from data entry but still show their label on records that use them. Division names come from the database (name_en/name_si/name_ta), not from the language files.
Printing: reports and exports open server-rendered pages (/report/..., /export/...).
4.5 Request flow example
Loading
5. Security and access model
Aspect	Implementation
Network exposure	Listens on 127.0.0.1 only by default. Changing -addr to a LAN address would expose it and is not a supported set-up.
Accounts	The first-run setup creates the first officer and login; each officer handover can add the next officer's login. Passwords (4+ characters) and recovery keys are hashed with bcrypt (default cost). Setup refuses to run again once complete.
Password recovery	The officer creates a one-time recovery key (16 characters, shown once, kept by the DS office). POST /api/password-reset (public, the sign-in screen's "Forgot password?") takes username + key + new password; 5 failed attempts per username lock it for 15 minutes; a successful reset uses the key up and ends that user's sessions. The UI reminds the officer until a key exists.
Sessions	Random 192-bit token in an HttpOnly, SameSite=Lax cookie egnnet_session, valid 12 hours. Sessions live in memory, so restarting the app signs the officer out.
Authorisation	Every non-public route is wrapped in s.auth. There is one role in practice (gn_officer); the officer is also the administrator of their install, so Settings endpoints need only a signed-in user. role, scope_level and scope_id on app_user are reserved for the central tier.
Division scope	Officers are linked to GN divisions through officer_assignment. Lists, stats, filters, reports, inventory, diary, transfers and documents are limited to the active division (the "workspace"), or to all current assignments when none is chosen. Creating a household, deleting a household and the office registers check that the division is assigned. A handover only moves divisions the outgoing officer holds.
Sensitive actions	Handover, restore in Settings and creating a recovery key need the signed-in officer's password again; a handover to an officer already on the PC also needs that officer's password.
Public endpoints	Only config, version, setup, login/logout, /api/me, i18n, the division lists, POST /api/password-reset, and POST /api/restore (refused once setup is done). /report/handover/{id} accepts a session or a one-hour print token (so the outgoing officer can print right after being signed out).
SQL injection	Values are always bound parameters. Column and table names come from fixed whitelists in code (asset collections, filter field registry), never from requests.
XSS	The SPA escapes every value with esc(); server-rendered reports escape with html.EscapeString.
Uploads	Photos are limited to JPEG, PNG or WebP (sniffed), at most 5 MiB; files are stored under generated names; paths are reduced with filepath.Base. Up to 30 pictures per document report. Backup zips for restore are limited to 4 GiB and only restore into the known picture folders.
Logging	app_log and logs/app.log record user, action and a short detail. Request bodies and citizen data are never logged; 5xx responses log only method, path (UUIDs) and status.
Updates	Downloads only from the project's GitHub releases over HTTPS, verified against SHA256SUMS.txt before the exe is swapped. Nothing installs without the officer's approval.
Data at rest	The database is a plain SQLite file in the user's profile. Encryption at rest is left to Windows (BitLocker).
Known gaps (acceptable for a single-officer desktop install, to close before any multi-user or central deployment):

Record-level endpoints that take a household, member or asset ID (get/update household, member and welfare CRUD, asset collections) do not re-check that the record's division is assigned to the officer.
Most audit_log rows record the action and the record, but not a before/after diff.
audit_log rows older than the log retention window (default 180 days) are pruned with the operational log, so the audit trail is not a permanent history.
6. Cross-cutting features
6.1 Workspace (active division)
An officer can be assigned to several GN divisions. After login, an officer with one division works in it directly; an officer with several picks one (workspace picker) and can switch from the top-bar chip. The choice is kept in app_user.active_division_id and in the session (session.activeDivision). scopedDivisions() returns the active division for every read. Divisions can be added or ended later from Settings → My GN divisions (mydivisions.go). Ending a division sets is_current=0 and end_date; the records stay.

6.2 Localisation
UI text: internal/web/i18n/{en,si,ta}.json, served by GET /api/i18n/{lang} and also read by the server-rendered reports.
Coded values: lookup_option.name_en/name_si/name_ta; GET /api/lookups?lang= returns the requested language, falling back to English when a label is empty.
Admin hierarchy and welfare programmes carry their own name_en/si/ta columns.
Labels follow the official forms (DCS Census 2024 Form F3 wording for citizen attributes).
6.3 Search and criteria filter
Quick search (GET /api/households?q=): head name, household number, and any member's English or Sinhala name or NIC, plus a village filter. Capped at 500 rows.
Advanced criteria filter (filter.go): the UI builds a list of conditions with match all/any; the server turns them into SQL from a fixed registry of 33 fields at household or person level (age from DOB, gender, religion, education, employment, pension, member flags, village, income bracket, income sources, welfare programme and number, housing materials, water, electricity, vehicles...). Ordinal lookups such as income bracket support ranges. Results list at household or person level, export to CSV (/export/filter.csv, UTF-8 with BOM for Excel) or a printable page (/report/filter), and can be saved per user (saved_filter).
Performance relies on indexes on every household child table (see the Database design document); a test guards the query plans. SQLite FTS was considered and deliberately not used.
6.4 Reports and printing
Reports are rendered on the server as self-contained A4 HTML pages with a print stylesheet; the officer prints them or uses the browser's Save as PDF. This keeps the binary free of a PDF engine and lets the browser shape Sinhala and Tamil text correctly. Reports:

Route	Content
/report/household/{id}	Full household form with members, welfare and assets
/report/division/{id}	Division summary (dashboard print)
/report/filter	Result of a criteria filter
/report/documents	Document register for a date range
/report/document/{id}	One document record with its pictures
/report/handover/{id}	Officer handover record with both officers' accepted statements and signature lines
Every report takes ?lang=en|si|ta (default: the install's default language).

6.5 Files on disk (app-data folder)
%LOCALAPPDATA%\eGNnet\            (Linux: ~/.egnnet/)
├── eGNnet.db                     SQLite database (all records)
├── photos\<member-id>.<ext>      member photos (member.photo_path = file name)
├── documents\<report-id>\...     pictures attached to document reports
├── logs\app.log                  current operational log segment (JSONL)
├── logs\app-<timestamp>.log.gz   rotated segments (>5 MiB), pruned by retention
├── backups\eGNnet-backup-<stamp>.zip   daily backups (folder configurable)
└── WebView2\                     WebView2 browser profile (Windows)
The program itself is installed separately (%LOCALAPPDATA%\Programs\eGNnet\eGNnet.exe by the installer). Uninstalling never removes the app-data folder.

6.6 Background jobs
Job	Schedule	What it does
Backup (backup.go)	First run of the day, then checked hourly (also before a restore)	VACUUM INTO a consistent snapshot, zip it with photos/ and documents/ to a temp file, rename into place. Then grandfather-father-son retention: keep newest per day for 7 days, per week for 4 weeks, per month for 6 months (configurable), plus anything from the last 24 hours. Only files named like eGNnet backups are ever deleted.
Log retention (applog.go)	Daily sweep	Deletes app_log and audit_log rows and rotated log files older than log_retention_days (default 180).
Update check (updater.go)	20 s after start, then every 6 h (can be turned off)	Queries GitHub for the newest build of this binary's channel and shows a banner.
6.7 In-app updates
Loading
Channels: production builds (env=prod) follow the latest versioned release; dev builds follow the rolling dev pre-release. Local builds without release ldflags never update.
Swap: the new binary is downloaded next to the running exe, checked against SHA256SUMS.txt, the running exe is renamed to *.old (Windows allows renaming a running exe) and the new file takes its name. *.old is removed on the next start.
Restart: the server stops, backups finish, the database closes, the new exe starts with -update-restart (it waits up to 30 s for the port) and the old process exits.
If the exe folder is not writable, the app links to the release page instead.
EGNNET_UPDATE_API points the updater at a fake GitHub API for testing.
6.8 Issue reporting
Officers report bugs, suggestions and questions from Settings. Each report is stored in issue_report with a diagnostics block (version, commit, environment, OS and recent operational-log lines; never citizen data). The app then opens a pre-addressed email (to the configured group, app_config.issue_email) in the officer's own mail client, or lets them copy it. github_issue_number and synced are reserved for a future mailbox-to-GitHub automation.

6.9 Officer accounts and handover
The records on a PC belong to the GN division, not to the officer. Settings → Officer handover moves some or all of the officer's divisions to the next officer, with both officers at the computer:

The outgoing officer picks the divisions, date (today or earlier) and reason (retirement, transfer, promotion, leave, other) and confirms with their password.
The incoming officer is either a new officer (name, NIC, contact, username, password; a login and a recovery key are created for them) or an officer already on this PC (an acting officer, or one coming back), who confirms with their own password.
Both officers tick every acceptance statement (wording in the i18n files as handover_ack_<code>; the server checks the codes).
In one transaction: assignments end and start on the handover date, a completed work_transfer is written per division, and an officer_handover row is saved.
On a full handover the outgoing officer is signed out and their login switched off; their officer row and history remain. A one-hour print token lets them print the handover record straight away. The register (GET /api/handover/register) lists past handovers, and GET /api/handover/history shows who held each division and when.
Officers can also correct their own details (PUT /api/officer/me), change their password and create a recovery key from Settings.

6.10 Restore from a backup
restore.go restores a backup zip either on the first-run screen of a new PC (moving to a new computer) or from Settings → Backups on a PC in use (password confirmation and a safety backup first). The backup database is attached and its rows copied into the live database table by table, using the columns both have, so older backups restore into newer versions; then migrate() runs and every session ends. See the Database design document.

7. Build, packaging and release
Loading
Version: the VERSION file; build metadata is injected with -ldflags "-X main.appEnv=... -X main.version=... -X main.commit=...".
Windows resources (rsrc_windows_amd64.syso) are regenerated by CI from winres/icon.png with go run ./tools/genwinres so the file version matches the release.
Installer: Inno Setup 6 script installer/eGNnet.iss, per-user install (no admin rights), Start-menu and optional desktop shortcut, uninstaller, closes a running eGNnet before upgrading, warns if WebView2 is missing. The installer ships only the exe; the database is created and seeded on first start.
Details: see the Tech stack part of this document.

8. Future: central tier (not built)
The local data model is ready for a later roll-up to a Divisional Secretariat or district server: every record has a UUID, timestamps and a soft-delete marker, and changes go through the audit log.

Loading
Intended approach:

Push: each office keeps a watermark and sends rows changed since it (by updated_at, including soft-deleted rows). The centre upserts by UUID, so a repeated or interrupted sync is harmless.
Ownership: each office is the only writer for its own divisions, so the centre is a read/roll-up model and conflicts are rare by design.
Pull: officer PCs are not reachable from outside, so central requests wait for the next check-in.
Security: TLS, a per-office credential that only authorises that office's divisions.
Before building it: close the known gaps in §5 (record-level division checks, audit diffs, audit retention vs. watermarks), and use the reserved app_user.role/scope_level/scope_id columns for central roles.
Tech stack
1. Why this stack
The requirements that shaped the stack: deploy on an ordinary Windows PC with minimal dependencies and no separate database server, work offline, support Sinhala and Tamil, be reusable for any GN division, and be ready for a future central tier.

Decision	Reason	Alternatives considered
Go, single binary	Compiles to one self-contained exe for Windows and Linux from any host; no runtime to install; strong standard library (HTTP, JSON, zip, gzip, crypto).	Java (needs a JRE), .NET (runtime or large self-contained bundle), Node/Electron (large, many dependencies), Python (packaging on Windows).
SQLite, pure-Go driver	Zero-admin, one file, easy to back up; modernc.org/sqlite avoids CGO, so cross-compiling and the single-exe goal keep working.	MySQL/PostgreSQL (a server to install and secure), mattn/go-sqlite3 (needs CGO and a C toolchain).
Local web UI	HTML/CSS renders Sinhala and Tamil correctly with system fonts, is quick to build forms in, and is the same UI a future central portal can reuse.	Native GUI toolkits (weak complex-script support, more code).
WebView2 via go-webview2	Gives a real app window (own icon, title bar, taskbar entry, no browser chrome) using the engine already in Windows 10/11, while staying pure Go.	Wails (its own CLI toolchain and build step), Electron (bundles Chromium, ~100 MB+), plain browser (browser chrome, officers close the wrong tab).
Vanilla JS, no build step	Nothing to install to work on the UI; the files are embedded as-is; no npm supply chain in the shipped product.	React/Vue/Svelte (a Node toolchain and a build step for a small app).
HTML print reports	The browser shapes Sinhala/Tamil properly and produces PDFs; keeps the binary small and dependency-free.	A Go PDF library (complex-script shaping is poor), bundling headless Chromium (size).
Inno Setup	Free, scriptable, produces a small per-user installer with shortcuts and an uninstaller; runs on CI.	MSI/WiX (heavier), NSIS (similar, less readable scripts).
GitHub Releases for updates	Already where builds are published; no server to run; checksums published with each release.	Own update server.
2. Repository layout
.
├── main.go, server.go, auth.go, db.go, ...   Go backend (package main), one file per module
├── *_test.go                                  Go tests (standard testing package)
├── ui_windows.go / ui_other.go                Platform UI shells (build tags)
├── rsrc_windows_amd64.syso                    Generated Windows resources (icon, manifest, version)
├── internal/
│   ├── db/
│   │   ├── schema.sql                         All tables and indexes (runs on every start)
│   │   ├── seed.sql                           Lookup options + welfare programmes (empty DB only)
│   │   ├── lookup_updates.sql                 Idempotent lookup changes after v0.1
│   │   ├── divisions.sql                      National admin hierarchy (14,020 GN divisions)
│   │   └── gn_numbers.csv                     Traditional GN numbers by LIFe code
│   └── web/
│       ├── index.html, app.js, styles.css     The SPA
│       └── i18n/en.json, si.json, ta.json     UI text
├── tools/
│   ├── genwinres/                             Go tool: builds the .syso and .ico from winres/icon.png
│   └── gnnumbers/gen_gn_numbers.py            Regenerates gn_numbers.csv from the NSDI GN layer
├── winres/icon.png                            Source icon
├── installer/
│   ├── eGNnet.iss                             Inno Setup script
│   ├── build-installer.ps1                    Builds eGNnet-Setup-<version>.exe
│   └── test-install.ps1                       Install / launch / upgrade / uninstall test
├── .github/workflows/                         build.yml, prerelease.yml, release.yml
├── docs/                                      Technical documentation (this folder)
├── VERSION                                    Base version, e.g. 0.4.3
└── go.mod, go.sum
3. Developer set-up
Requirements: Go (the version in go.mod). Nothing else is needed to build, run and test on Linux, macOS or Windows. Inno Setup 6 is only needed to build the installer (Windows).

git clone https://github.com/thilina227/eGNnet.git
cd eGNnet
go run . --db /tmp/dev.db             # serves http://127.0.0.1:8777 and opens the browser
go run . --no-open --addr 127.0.0.1:9000 --db /tmp/dev.db   # server only, other port
A fresh database shows the first-run setup wizard. Use a throw-away --db path during development so your own install's data is not touched.

Command-line flags:

Flag	Default	Purpose
-addr	127.0.0.1:8777	Listen address
-db	<app-data>/eGNnet.db	Database file
-no-open	off	Server only; no window or browser
-browser	off	Windows: use the default browser instead of the app window
-devtools	off	Windows: enable right-click menu and WebView2 developer tools
-update-restart	—	Internal: set by the updater when it restarts the app
Environment variable: EGNNET_UPDATE_API replaces https://api.github.com for updater tests.

UI changes need no build step: edit files under internal/web/ and restart (go run .), since they are embedded at compile time.

Tests
go vet ./...
go test ./...
The test suite (13 test files, 25 test functions plus subtests) opens real SQLite databases in temp folders and calls handlers through httptest. It covers division management, officer accounts, password recovery, handover and restore, household delete, the criteria filter, income brackets, employment/welfare fields, document reports, inventory assets, backups and retention, the updater (against a fake GitHub API), division-data migration, GN numbers, and query plans (search_index_test.go).

Note: CI currently runs go vet and the builds but not go test; run the tests locally before opening a pull request.

4. Building
Because there is no CGO, every target cross-compiles from any host.

# Linux
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o egnnet .

# Windows GUI build (app window, no console)
go run ./tools/genwinres -version 0.4.3 -ico dist/eGNnet.ico   # refresh icon/version resources
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath \
  -ldflags "-s -w -H=windowsgui -X main.appEnv=dev -X main.version=0.4.3-dev -X main.commit=$(git rev-parse --short HEAD)" \
  -o eGNnet.exe .
Build metadata (buildinfo.go):

Variable	Meaning	Local default
main.appEnv	dev or prod; selects the update channel	dev
main.version	Shown in the app and used by the updater	0.1.0-dev
main.commit	Short git commit	unknown
A local build without these ldflags reports 0.1.0-dev and never offers updates. GET /api/version returns all three.

Installer
On Windows with Inno Setup 6 (the script installs it with Chocolatey if missing):

installer\build-installer.ps1    # expects dist\eGNnet.exe and dist\eGNnet.ico
installer\test-install.ps1       # optional: install, shortcuts, launch, upgrade, uninstall
Installer facts: per-user install to %LOCALAPPDATA%\Programs\eGNnet with no admin rights (PrivilegesRequired=lowest), so the in-app updater can replace the exe; Start-menu shortcut and optional desktop shortcut; uninstaller in Windows Settings → Apps; closes a running eGNnet before upgrading or uninstalling and waits (up to 15 s) for the process to exit so the exe can be replaced; warns if WebView2 is missing; never touches the app-data folder. The AppId in eGNnet.iss identifies the product for upgrades and must never change.

5. CI/CD and releases
Workflow	Trigger	Jobs
build.yml	Every pull request to dev or main (and manual)	go vet; build Windows + Linux (env=dev) as artifacts; windows-smoke: launch eGNnet.exe on a Windows runner, check the WebView2 window and the server, upload a screenshot; installer: build the installer and run test-install.ps1 with screenshots
prerelease.yml	Push to dev	Vet, build dev binaries and the installer, publish them to the rolling dev pre-release with SHA256SUMS.txt
release.yml	Push to main	Vet, build production binaries (env=prod) and the installer, publish a GitHub Release tagged v<VERSION>-build.<run number> with eGNnet-Setup-<version>.exe, eGNnet.exe, egnnet-linux-amd64 and SHA256SUMS.txt
Branching: feature branch → pull request to dev → promote dev to main to release. The base version is the VERSION file; bump it to start a new version line.

The in-app updater consumes these releases: production builds follow /releases/latest, dev builds follow /releases/tags/dev, and both verify the download against SHA256SUMS.txt (see Architecture §6.7).

6. Runtime requirements (officer's PC)
Item	Requirement
OS	Windows 10 or 11, 64-bit (Linux x64 also works, in browser mode)
Windows components	Microsoft Edge WebView2 Runtime (included in Windows 11 and with Edge on Windows 10; without it eGNnet falls back to the browser)
Rights	Standard user; no administrator rights needed
Disk	About 20 MB for the program; the database grows with records; photos and backups need extra space
Network	None to work. Internet only for update checks and downloads
Port	127.0.0.1:8777 free (another eGNnet already on it is detected and brought forward)
Code repository
Item	Detail
Repository	https://github.com/thilina227/eGNnet
Visibility	Public. Anyone can view the code, clone it and download releases. Pushing and merging need collaborator access from the owner.
Owner	Thilina Jayawardana (GitHub: thilina227)
License	Apache License 2.0
Language	Go 1.26 (backend), vanilla JavaScript / HTML / CSS (UI)
Size	~9,950 lines of Go (incl. tests), ~2,700 lines of JavaScript, ~730-line SQL schema
Current version	0.4.3 (VERSION file); latest release v0.4.3-build.15
Branches	main = production line (every push publishes a release); dev = development line (every push updates the rolling dev pre-release); feature branches merge into dev by pull request
Releases	GitHub Releases: eGNnet-Setup-<version>.exe, eGNnet.exe, egnnet-linux-amd64, SHA256SUMS.txt
CI	GitHub Actions: build.yml (PRs), prerelease.yml (dev), release.yml (main)
Technical docs in repo	docs/architecture.md, docs/database.md, docs/tech-stack.md
Working with the repository
The repository is public, so anyone can clone it. To push branches and open pull requests from the main repository you need collaborator access from the owner; otherwise fork it and open a pull request from the fork.

git clone https://github.com/thilina227/eGNnet.git
cd eGNnet
go test ./...                      # run the tests
go run . --db /tmp/dev.db          # run locally at http://127.0.0.1:8777
git checkout -b feature/my-change  # branch from dev, open a PR to dev
Release flow: feature branch → pull request to dev (CI builds, smoke-tests the Windows exe and the installer) → merge → promote dev to main by pull request → release.yml publishes the release and installed copies offer the update to officers.

The repository layout, build commands and CI jobs are described in detail in the Tech stack part of this document.

About this document
Developer	Thilina Jayawardana, Principal Software Engineer
Education	BSc in Computer Science (UWU), MSc in Software Architecture (UOM)
Software	eGNnet, Grama Niladhari household records system
Version	0.4.3, December 2026
Repository	https://github.com/thilina227/eGNnet
License	Apache License 2.0
A printable PDF of this page: [eGNnet-technical-documentation.pdf](https://github.com/thilina227/eGNnet/blob/dev/docs/guides/eGNnet-technical-documentation.pdf)