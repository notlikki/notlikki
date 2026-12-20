![Likhith · @notlikki · AI agents and distributed systems](./header.svg)

Hey, I’m **Likki**. I like chasing bugs that only show up when two things happen at once. I also build tools for comparing code and recovering images.

## Open source

**[WhisperKey ↗](https://github.com/ozkanerbatuhan/whisperkey/pull/18)** &nbsp; `Merged`<br>
Fixed a read-aloud bug that made the narrator say a chapter title twice when a file started with a blank line.

**[BeeAI Framework ↗](https://github.com/i-am-bee/beeai-framework/issues/2181)** &nbsp; `Reproduced`<br>
How does a message come back after you clear a conversation? I paused a summary request, reset memory, then let the old response finish. The deleted text showed up in the next prompt. [See the Python fix proposed by @yakumo-hx](https://github.com/i-am-bee/beeai-framework/pull/2184).

**[Session Bridge ↗](https://github.com/jordanrburger/session-bridge/pull/49)** &nbsp; `Proposed fix`<br>
Two agents updated different fields of the same task. Both writes succeeded, but one change vanished. I moved the read inside the SQLite write transaction and added a test with two connections.

## Things I’ve built

<table>
<tr>
<td width="50%" valign="top">

### [IRIS ↗](https://github.com/notlikki/Iris)

Recover an original image from a cropped or edited copy. IRIS looks up the original using an embedded key and shows what changed.

`Java` `Spring Boot` `React`

</td>
<td width="50%" valign="top">

### [CodeWinnow ↗](https://github.com/notlikki/codewinnow)

Compare Python programs even after someone renames variables or reformats the code. CodeWinnow compares fingerprints from tokens and syntax trees.

`Python` `AST` `Winnowing`

</td>
</tr>
</table>

<p align="center">
<a href="https://github.com/notlikki?tab=repositories">Repositories</a> &nbsp; · &nbsp;
<a href="https://github.com/pulls?q=is%3Apr+author%3Anotlikki+is%3Amerged">Merged work</a> &nbsp; · &nbsp;
<a href="https://github.com/agno-agi/agno/issues/12518">Agno bug report</a> &nbsp; · &nbsp;
<a href="https://github.com/pulls?q=is%3Apr+author%3Anotlikki">All pull requests</a>
</p>
