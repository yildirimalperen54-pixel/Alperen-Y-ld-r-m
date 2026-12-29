# Basic writing and formatting syntax

Create sophisticated formatting for your prose and code on GitHub with simple syntax.

## Headings

To create a heading, add one to six <kbd>#</kbd> symbols before your heading text. The number of <kbd>#</kbd> you use will determine the hierarchy level and typeface size of the heading.

```markdown
# A first-level heading
## A second-level heading
### A third-level heading
```

![Screenshot of rendered GitHub Markdown showing sample h1, h2, and h3 headers, which descend in type size and visual weight to show hierarchy level.](/assets/images/help/writing/headings-rendered.png)

When you use two or more headings, GitHub automatically generates a table of contents that you can access by clicking the "Outline" menu icon <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-list-unordered" aria-label="Table of Contents" role="img"><path d="M5.75 2.5h8.5a.75.75 0 0 1 0 1.5h-8.5a.75.75 0 0 1 0-1.5Zm0 5h8.5a.75.75 0 0 1 0 1.5h-8.5a.75.75 0 0 1 0-1.5Zm0 5h8.5a.75.75 0 0 1 0 1.5h-8.5a.75.75 0 0 1 0-1.5ZM2 14a1 1 0 1 1 0-2 1 1 0 0 1 0 2Zm1-6a1 1 0 1 1-2 0 1 1 0 0 1 2 0ZM2 4a1 1 0 1 1 0-2 1 1 0 0 1 0 2Z"></path></svg> within the file header. Each heading title is listed in the table of contents and you can click a title to navigate to the selected section.

![Screenshot of a README file with the drop-down menu for the table of contents exposed. The table of contents icon is outlined in dark orange.](/assets/images/help/repository/headings-toc.png)

## Styling text

You can indicate emphasis with bold, italic, strikethrough, subscript, or superscript text in comment fields and `.md` files.

| Style                  | Syntax              | Keyboard shortcut                                                                     | Example                                  | Output                                 |                                                   |
| ---------------------- | ------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------- | -------------------------------------- | ------------------------------------------------- |
| Bold                   | `** **` or `__ __`  | <kbd>Command</kbd>+<kbd>B</kbd> (Mac) or <kbd>Ctrl</kbd>+<kbd>B</kbd> (Windows/Linux) | `**This is bold text**`                  | **This is bold text**                  |                                                   |
| Italic                 | `* *` or `_ _`      | <kbd>Command</kbd>+<kbd>I</kbd> (Mac) or <kbd>Ctrl</kbd>+<kbd>I</kbd> (Windows/Linux) | `_This text is italicized_`              | *This text is italicized*              |                                                   |
| Strikethrough          | `~~ ~~` or `~ ~`    | None                                                                                  | `~~This was mistaken text~~`             | ~~This was mistaken text~~             |                                                   |
| Bold and nested italic | `** **` and `_ _`   | None                                                                                  | `**This text is _extremely_ important**` | **This text is *extremely* important** |                                                   |
| All bold and italic    | `*** ***`           | None                                                                                  | `***All this text is important***`       | ***All this text is important***       | <!-- markdownlint-disable-line emphasis-style --> |
| Subscript              | `<sub> </sub>`      | None                                                                                  | `This is a <sub>subscript</sub> text`    | This is a <sub>subscript</sub> text    |                                                   |
| Superscript            | `<sup> </sup>`      | None                                                                                  | `This is a <sup>superscript</sup> text`  | This is a <sup>superscript</sup> text  |                                                   |
| Underline              | `<ins> </ins>`      | None                                                                                  | `This is an <ins>underlined</ins> text`  | This is an <ins>underlined</ins> text  |                                                   |

## Quoting text

You can quote text with a <kbd>></kbd>.

```markdown
Text that is not a quote

> Text that is a quote
```

Quoted text is indented with a vertical line on the left and displayed using gray type.

![Screenshot of rendered GitHub Markdown showing the difference between normal and quoted text.](/assets/images/help/writing/quoted-text-rendered.png)

> [!NOTE]
> When viewing a conversation, you can automatically quote text in a comment by highlighting the text, then typing <kbd>R</kbd>. You can quote an entire comment by clicking <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-kebab-horizontal" aria-label="The horizontal kebab icon" role="img"><path d="M8 9a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3ZM1.5 9a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Zm13 0a1.5 1.5 0 1 0 0-3 1.5 1.5 0 0 0 0 3Z"></path></svg>, then **Quote reply**. For more information about keyboard shortcuts, see [Keyboard shortcuts](/en/get-started/accessibility/keyboard-shortcuts).

## Quoting code

You can call out code or a command within a sentence with single backticks. The text within the backticks will not be formatted. You can also press the <kbd>Command</kbd>+<kbd>E</kbd> (Mac) or <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) keyboard shortcut to insert the backticks for a code block within a line of Markdown.

```markdown
Use `git status` to list all new or modified files that haven't yet been committed.
```

![Screenshot of rendered GitHub Markdown showing that characters surrounded by backticks are shown in a fixed-width typeface, highlighted in light gray.](/assets/images/help/writing/inline-code-rendered.png)

To format code or text into its own distinct block, use triple backticks.

````markdown
Some basic Git commands are:
```
git status
git add
git commit
```
````

![Screenshot of rendered GitHub Markdown showing a simple code block without syntax highlighting.](/assets/images/help/writing/code-block-rendered.png)

For more information, see [Creating and highlighting code blocks](/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks).

If you are frequently editing code snippets and tables, you may benefit from enabling a fixed-width font in all comment fields on GitHub. For more information, see [About writing and formatting on GitHub](/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github#enabling-fixed-width-fonts-in-the-editor).

## Supported color models

In issues, pull requests, and discussions, you can call out colors within a sentence by using backticks. A supported color model within backticks will display a visualization of the color.

```markdown
The background color is `#ffffff` for light mode and `#000000` for dark mode.
```

![Screenshot of rendered GitHub Markdown showing how HEX values within backticks create small circles of color, here white and then black.](/assets/images/help/writing/supported-color-models-rendered.png)

Here are the currently supported color models.

| Color | Syntax                      | Example                             | Output                                                                                                                                                                         |
| ----- | --------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HEX   | <code>\`#RRGGBB\`</code>    | <code>\`#0969DA\`</code>            | ![Screenshot of rendered GitHub Markdown showing how HEX value #0969DA appears with a blue circle.](/assets/images/help/writing/supported-color-models-hex-rendered.png)       |
| RGB   | <code>\`rgb(R,G,B)\`</code> | <code>\`rgb(9, 105, 218)\`</code>   | ![Screenshot of rendered GitHub Markdown showing how RGB value 9, 105, 218 appears with a blue circle.](/assets/images/help/writing/supported-color-models-rgb-rendered.png)   |
| HSL   | <code>\`hsl(H,S,L)\`</code> | <code>\`hsl(212, 92%, 45%)\`</code> | ![Screenshot of rendered GitHub Markdown showing how HSL value 212, 92%, 45% appears with a blue circle.](/assets/images/help/writing/supported-color-models-hsl-rendered.png) |

> [!NOTE]
>
> * A supported color model cannot have any leading or trailing spaces within the backticks.
> * The visualization of the color is only supported in issues, pull requests, and discussions.

## Links

You can create an inline link by wrapping link text in brackets `[ ]`, and then wrapping the URL in parentheses `( )`. You can also use the keyboard shortcut <kbd>Command</kbd>+<kbd>K</kbd> to create a link. When you have text selected, you can paste a URL from your clipboard to automatically create a link from the selection.

You can also create a Markdown hyperlink by highlighting the text and using the keyboard shortcut <kbd>Command</kbd>+<kbd>V</kbd>. If you'd like to replace the text with the link, use the keyboard shortcut <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>.

`This site was built using [GitHub Pages](https://pages.github.com/).`

![Screenshot of rendered GitHub Markdown showing how text within brackets, "GitHub Pages," appears as a blue hyperlink.](/assets/images/help/writing/link-rendered.png)

> [!NOTE]
> GitHub automatically creates links when valid URLs are written in a comment. For more information, see [Autolinked references and URLs](/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls).

## Section links

You can link directly to any section that has a heading. To view the automatically generated anchor in a rendered file, hover over the section heading to expose the <svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-link" aria-label="the link" role="img"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg> icon and click the icon to display the anchor in your browser.

![Screenshot of a README for a repository. To the left of a section heading, a link icon is outlined in dark orange.](/assets/images/help/repository/readme-links.png)

If you need to determine the anchor for a heading in a file you are editing, you can use the following basic rules:

* Letters are converted to lower-case.
* Spaces are replaced by hyphens (`-`). Any other whitespace or punctuation characters are removed.
* Leading and trailing whitespace are removed.
* Markup formatting is removed, leaving only the contents (for example, `_italics_` becomes `italics`).
* If the automatically generated anchor for a heading is identical to an earlier anchor in the same document, a unique identifier is generated by appending a hyphen and an auto-incrementing integer.

For more detailed information on the requirements of URI fragments, see [RFC 3986: Uniform Resource Identifier (URI): Generic Syntax, Section 3.5](https://www.rfc-editor.org/rfc/rfc3986#section-3.5).

The code block below demonstrates the basic rules used to generate anchors from headings in rendered content.

```markdown
# Example headings

## Sample Section

## This'll be a _Helpful_ Section About the Greek Letter Θ!
A heading containing characters not allowed in fragments, UTF-8 characters, two consecutive spaces between the first and second words, and formatting.

## This heading is not unique in the file

TEXT 1

## This heading is not unique in the file

TEXT 2

# Links to the example headings above

Link to the sample section: [Link Text](#sample-section).

Link to the helpful section: [Link Text](#thisll-be-a-helpful-section-about-the-greek-letter-Θ).

Link to the first non-unique section: [Link Text](#this-heading-is-not-unique-in-the-file).

Link to the second non-unique section: [Link Text](#this-heading-is-not-unique-in-the-file-1).
```

> [!NOTE]
> If you edit a heading, or if you change the order of headings with "identical" anchors, you will also need to update any links to those headings as the anchors will change.

## Relative links

You can define relative links and image paths in your rendered files to help readers navigate to other files in your repository.

A relative link is a link that is relative to the current file. For example, if you have a README file in root of your repository, and you have another file in *docs/CONTRIBUTING.md*, the relative link to *CONTRIBUTING.md* in your README might look like this:

```text
[Contribution guidelines for this project](docs/CONTRIBUTING.md)
```

GitHub will automatically transform your relative link or image path based on whatever branch you're currently on, so that the link or path always works. The path of the link will be relative to the current file. Links starting with `/` will be relative to the repository root. You can use all relative link operands, such as `./` and `../`.

Your link text should be on a single line. The example below will not work.

```markdown
[Contribution
guidelines for this project](docs/CONTRIBUTING.md)
```

Relative links are easier for users who clone your repository. Absolute links may not work in clones of your repository - we recommend using relative links to refer to other files within your repository.

## Custom anchors

You can use standard HTML anchor tags (`<a name="unique-anchor-name"></a>`) to create navigation anchor points for any location in the document. To avoid ambiguous references, use a unique naming scheme for anchor tags, such as adding a prefix to the `name` attribute value.

> [!NOTE]
> Custom anchors will not be included in the document outline/Table of Contents.

You can link to a custom anchor using the value of the `name` attribute you gave the anchor. The syntax is exactly the same as when you link to an anchor that is automatically generated for a heading.

For example:

```markdown
# Section Heading

Some body text of this section.

<a name="my-custom-anchor-point"></a>
Some text I want to provide a direct link to, but which doesn't have its own heading.

(… more content…)

[A link to that custom anchor](#my-custom-anchor-point)
```

> [!TIP]
> Custom anchors are not considered by the automatic naming and numbering behavior of automatic heading links.

## Line breaks

If you're writing in issues, pull requests, or discussions in a repository, GitHub will render a line break automatically:

```markdown
This example
Will span two lines
```

However, if you are writing in an .md file, the example above would render on one line without a line break. To create a line break in an .md file, you will need to include one of the following:

* Include two spaces at the end of the first line.
  <pre>
  This example&nbsp;&nbsp;
  Will span two lines
  </pre>

* Include a backslash at the end of the first line.

  ```markdown
  This example\
  Will span two lines
  ```

* Include an HTML single line break tag at the end of the first line.

  ```markdown
  This example<br/>
  Will span two lines
  ```

If you leave a blank line between two lines, both .md files and Markdown in issues, pull requests, and discussions will render the two lines separated by the blank line:

```markdown
This example

Will have a blank line separating both lines
```

## Images

You can display an image by adding <kbd>!</kbd> and wrapping the alt text in `[ ]`. Alt text is a short text equivalent of the information in the image. Then, wrap the link for the image in parentheses `()`.

`![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](https://myoctocat.com/assets/images/base-octocat.svg)`

![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](/assets/images/help/writing/image-rendered.png)

GitHub supports embedding images into your issues, pull requests, discussions, comments and `.md` files. You can display an image from your repository, add a link to an online image, or upload an image. For more information, see [Uploading assets](#uploading-assets).

> [!NOTE]
> When you want to display an image that is in your repository, use relative links instead of absolute links.

Here are some examples for using relative links to display an image.

| Context                                                     | Relative Link                                                          |
| ----------------------------------------------------------- | ---------------------------------------------------------------------- |
| In a `.md` file on the same branch                          | `/assets/images/electrocat.png`                                        |
| In a `.md` file on another branch                           | `/../main/assets/images/electrocat.png`                                |
| In issues, pull requests and comments of the repository     | `../blob/main/assets/images/electrocat.png?raw=true`                   |
| In a `.md` file in another repository                       | `/../../../../github/docs/blob/main/assets/images/electrocat.png`      |
| In issues, pull requests and comments of another repository | `../../../github/docs/blob/main/assets/images/electrocat.png?raw=true` |

> [!NOTE]
> The last two relative links in the table above will work for images in a private repository only if the viewer has at least read access to the private repository that contains these images.

For more information, see [Relative Links](#relative-links).

### The Picture element

The `<picture>` HTML element is supported.

## Lists

You can make an unordered list by preceding one or more lines of text with <kbd>-</kbd>, <kbd>\*</kbd>, or <kbd>+</kbd>.

```markdown
- George Washington
* John Adams
+ Thomas Jefferson
```

![Screenshot of rendered GitHub Markdown showing a bulleted list of the names of the first three American presidents.](/assets/images/help/writing/unordered-list-rendered.png)

To order your list, precede each line with a number.

```markdown
1. James Madison
2. James Monroe
3. John Quincy Adams
```

![Screenshot of rendered GitHub Markdown showing a numbered list of the names of the fourth, fifth, and sixth American presidents.](/assets/images/help/writing/ordered-list-rendered.png)

### Nested Lists

You can create a nested list by indenting one or more list items below another item.

To create a nested list using the web editor on GitHub or a text editor that uses a monospaced font, like [Visual Studio Code](https://code.visualstudio.com/), you can align your list visually. Type space characters in front of your nested list item until the list marker character (<kbd>-</kbd> or <kbd>\*</kbd>) lies directly below the first character of the text in the item above it.

```markdown
1. First list item
   - First nested list item
     - Second nested list item
```

> [!NOTE]
> In the web-based editor, you can indent or dedent one or more lines of text by first highlighting the desired lines and then using <kbd>Tab</kbd> or <kbd>Shift</kbd>+<kbd>Tab</kbd> respectively.

![Screenshot of Markdown in Visual Studio Code showing indentation of nested numbered lines and bullets.](/assets/images/help/writing/nested-list-alignment.png)

![Screenshot of rendered GitHub Markdown showing a numbered item followed by nested bullets at two different levels of nesting.](/assets/images/help/writing/nested-list-example-1.png)

To create a nested list in the comment editor on GitHub, which doesn't use a monospaced font, you can look at the list item immediately above the nested list and count the number of characters that appear before the content of the item. Then type that number of space characters in front of the nested list item.

In this example, you could add a nested list item under the list item `100. First list item` by indenting the nested list item a minimum of five spaces, since there are five characters (`100. `) before `First list item`.

```markdown
100. First list item
     - First nested list item
```

![Screenshot of rendered GitHub Markdown showing a numbered item prefaced by the number 100 followed by a bulleted item nested one level.](/assets/images/help/writing/nested-list-example-3.png)

You can create multiple levels of nested lists using the same method. For example, because the first nested list item has seven characters (`␣␣␣␣␣-␣`) before the nested list content `First nested list item`, you would need to indent the second nested list item by at least two more characters (nine spaces minimum).

```markdown
100. First list item
     - First nested list item
       - Second nested list item
```

![Screenshot of rendered GitHub Markdown showing a numbered item prefaced by the number 100 followed by bullets at two different levels of nesting.](/assets/images/help/writing/nested-list-example-2.png)

For more examples, see the [GitHub Flavored Markdown Spec](https://github.github.com/gfm/#example-265).

## Task lists

To create a task list, preface list items with a hyphen and space followed by `[ ]`. To mark a task as complete, use `[x]`.

```markdown
- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:
```

![Screenshot showing the rendered version of the markdown. The references to issues are rendered as issue titles.](/assets/images/help/writing/task-list-rendered-simple.png)

If a task list item description begins with a parenthesis, you'll need to escape it with <kbd>\\</kbd>:

`- [ ] \(Optional) Open a followup issue`

For more information, see [About tasklists](/en/get-started/writing-on-github/working-with-advanced-formatting/about-tasklists).

## Mentioning people and teams

You can mention a person or [team](/en/organizations/organizing-members-into-teams) on GitHub by typing <kbd>@</kbd> plus their username or team name. This will trigger a notification and bring their attention to the conversation. People will also receive a notification if you edit a comment to mention their username or team name. For more information about notifications, see [About notifications](/en/subscriptions-and-notifications/concepts/about-notifications).

> [!NOTE]
> A person will only be notified about a mention if the person has read access to the repository and, if the repository is owned by an organization, the person is a member of the organization.

`@github/support What do you think about these updates?`

![Screenshot of rendered GitHub Markdown showing how the team mention "@github/support" renders as bold, clickable text.](/assets/images/help/writing/mention-rendered.png)

When you mention a parent team, members of its child teams also receive notifications, simplifying communication with multiple groups of people. For more information, see [About organization teams](/en/organizations/organizing-members-into-teams/about-teams).

Typing an <kbd>@</kbd> symbol will bring up a list of people or teams on a project. The list filters as you type, so once you find the name of the person or team you are looking for, you can use the arrow keys to select it and press either tab or enter to complete the name. For teams, enter the @organization/team-name and all members of that team will get subscribed to the conversation.

The autocomplete results are restricted to repository collaborators and any other participants on the thread.

## Referencing issues and pull requests

You can bring up a list of suggested issues and pull requests within the repository by typing <kbd>#</kbd>. Type the issue or pull request number or title to filter the list, and then press either tab or enter to complete the highlighted result.

For more information, see [Autolinked references and URLs](/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls).

## Referencing external resources

If custom autolink references are configured for a repository, then references to external resources, like a JIRA issue or Zendesk ticket, convert into shortened links. To know which autolinks are available in your repository, contact someone with admin permissions to the repository. For more information, see [Configuring autolinks to reference external resources](/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/configuring-autolinks-to-reference-external-resources).

## Uploading assets

You can upload assets like images by dragging and dropping, selecting from a file browser, or pasting. You can upload assets to issues, pull requests, comments, and `.md` files in your repository.

## Using emojis

You can add emoji to your writing by typing `:EMOJICODE:`, a colon followed by the name of the emoji.

`@octocat :+1: This PR looks great - it's ready to merge! :shipit:`

![Screenshot of rendered GitHub Markdown showing how emoji codes for +1 and shipit render visually as emoji.](/assets/images/help/writing/emoji-rendered.png)

Typing <kbd>:</kbd> will bring up a list of suggested emoji. The list will filter as you type, so once you find the emoji you're looking for, press **Tab** or **Enter** to complete the highlighted result.

For a full list of available emoji and codes, see [the Emoji-Cheat-Sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/github-actions-auto-update/README.md).

## Paragraphs

You can create a new paragraph by leaving a blank line between lines of text.

## Footnotes

You can add footnotes to your content by using this bracket syntax:

```text
Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].

[^1]: My reference.
[^2]: To add line breaks within a footnote, add 2 spaces to the end of a line.  
This is a second line.
```

The footnote will render like this:

![Screenshot of rendered Markdown showing superscript numbers used to indicate footnotes, along with optional line breaks inside a note.](/assets/images/help/writing/footnote-rendered.png)

> [!NOTE]
> The position of a footnote in your Markdown does not influence where the footnote will be rendered. You can write a footnote right after your reference to the footnote, and the footnote will still render at the bottom of the Markdown. Footnotes are not supported in wikis.

## Alerts

**Alerts**, also sometimes known as **callouts** or **admonitions**, are a Markdown extension based on the blockquote syntax that you can use to emphasize critical information. On GitHub, they are displayed with distinctive colors and icons to indicate the significance of the content.

Use alerts only when they are crucial for user success and limit them to one or two per article to prevent overloading the reader. Additionally, you should avoid placing alerts consecutively. Alerts cannot be nested within other elements.

To add an alert, use a special blockquote line specifying the alert type, followed by the alert information in a standard blockquote. Five types of alerts are available:

```markdown
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

Here are the rendered alerts:

![Screenshot of rendered Markdown alerts showing how Note, Tip, Important, Warning, and Caution render with different colored text and icons.](/assets/images/help/writing/alerts-rendered.png)

## Hiding content with comments

You can tell GitHub to hide content from the rendered Markdown by placing the content in an HTML comment.

```text
<!-- This content will not appear in the rendered Markdown -->
```

## Ignoring Markdown formatting

You can tell GitHub to ignore (or escape) Markdown formatting by using <kbd>\\</kbd> before the Markdown character.

`Let's rename \*our-new-project\* to \*our-old-project\*.`

![Screenshot of rendered GitHub Markdown showing how backslashes prevent the conversion of asterisks to italics.](/assets/images/help/writing/escaped-character-rendered.png)

For more information on backslashes, see Daring Fireball's [Markdown Syntax](https://daringfireball.net/projects/markdown/syntax#backslash).

> [!NOTE]
> The Markdown formatting will not be ignored in the title of an issue or a pull request.

## Disabling Markdown rendering

When viewing a Markdown file, you can click **Code** at the top of the file to disable Markdown rendering and view the file's source instead.

![Screenshot of a Markdown file in a repository showing options for interacting with the file. A button, labeled "Code", is outlined in dark orange.](/assets/images/help/writing/display-markdown-as-source-global-nav-update.png)

Disabling Markdown rendering enables you to use source view features, such as line linking, which is not possible when viewing rendered Markdown files.

## Further reading

* [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
* [About writing and formatting on GitHub](/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github)
* [Working with advanced formatting](/en/get-started/writing-on-github/working-with-advanced-formatting)
* [Quickstart for writing on GitHub](/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github)using UnityEngine;

public static class CourtSuperstarBootstrap
{
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    static void Launch()
    {
        if (Object.FindObjectOfType<CourtSuperstarGame>() != null) return;

        var root = new GameObject("COURT SUPERSTAR - Runtime Game");
        root.AddComponent<CourtSuperstarGame>();
    }
}using UnityEngine;

[System.Serializable]
public class TeamData
{
    public string name;
    public string hex;
    public string[] players;

    public TeamData(string n, string h, string[] p)
    {
        name = n;
        hex = h;
        players = p;
    }
}

public static class TeamDatabase
{
    public static readonly TeamData[] Teams = new TeamData[]
    {
        new TeamData("Atlanta Hawks","e03a3e",new string[]{"Jalen Johnson","Nickeil Alexander-Walker","CJ McCollum","Onyeka Okongwu","Dyson Daniels"}),
        new TeamData("Boston Celtics","007a33",new string[]{"Jayson Tatum","Derrick White","Paul George","Neemias Queta","Payton Pritchard"}),
        new TeamData("Brooklyn Nets","222222",new string[]{"Michael Porter Jr.","Julius Randle","Day'Ron Sharpe","Egor Dëmin","Mikel Brown Jr."}),
        new TeamData("Charlotte Hornets","00788c",new string[]{"Brandon Miller","Kon Knueppel","Coby White","Naz Reid","Moussa Diabaté"}),
        new TeamData("Chicago Bulls","ce1141",new string[]{"Josh Giddey","Matas Buzelis","Caleb Wilson","Norman Powell","Nic Claxton"}),
        new TeamData("Cleveland Cavaliers","860038",new string[]{"Donovan Mitchell","James Harden","Evan Mobley","Jarrett Allen","Peyton Watson"}),
        new TeamData("Dallas Mavericks","00538c",new string[]{"Cooper Flagg","Kyrie Irving","Max Christie","P.J. Washington","Daniel Gafford"}),
        new TeamData("Denver Nuggets","0e2240",new string[]{"Nikola Jokić","Jamal Murray","Aaron Gordon","Cameron Johnson","Christian Braun"}),
        new TeamData("Detroit Pistons","c8102e",new string[]{"Cade Cunningham","Jalen Duren","Ausar Thompson","John Collins","Duncan Robinson"}),
        new TeamData("Golden State Warriors","1d428a",new string[]{"Stephen Curry","Draymond Green","Brandin Podziemski","Yaxel Lendeborg","Al Horford"}),
        new TeamData("Houston Rockets","ba0c2f",new string[]{"Kevin Durant","Amen Thompson","Alperen Şengün","Fred VanVleet","Jabari Smith Jr."}),
        new TeamData("Indiana Pacers","fdbb30",new string[]{"Tyrese Haliburton","Pascal Siakam","Ivica Zubac","Andrew Nembhard","Aaron Nesmith"}),
        new TeamData("Los Angeles Clippers","1d42ba",new string[]{"Darius Garland","Rui Hachimura","Derrick Jones Jr.","Brook Lopez","Keaton Wagler"}),
        new TeamData("Los Angeles Lakers","552583",new string[]{"Luka Dončić","Austin Reaves","Walker Kessler","Quentin Grimes","Jake LaRavia"}),
        new TeamData("Memphis Grizzlies","5d76a9",new string[]{"Cameron Boozer","Zach Edey","Cedric Coward","Jaylen Wells","Ty Jerome"}),
        new TeamData("Miami Heat","98002e",new string[]{"Giannis Antetokounmpo","Bam Adebayo","Andrew Wiggins","Davion Mitchell","Klay Thompson"}),
        new TeamData("Milwaukee Bucks","00471b",new string[]{"Tyler Herro","Myles Turner","Jaime Jaquez Jr.","Ryan Rollins","Kyle Kuzma"}),
        new TeamData("Minnesota Timberwolves","236192",new string[]{"Anthony Edwards","LaMelo Ball","Rudy Gobert","Jaden McDaniels","Jonathan Kuminga"}),
        new TeamData("New Orleans Pelicans","0c2340",new string[]{"Zion Williamson","Trey Murphy III","Herbert Jones","Dejounte Murray","Yves Missi"}),
        new TeamData("New York Knicks","006bb6",new string[]{"Jalen Brunson","Karl-Anthony Towns","OG Anunoby","Josh Hart","Mikal Bridges"}),
        new TeamData("Oklahoma City Thunder","007ac1",new string[]{"Shai Gilgeous-Alexander","Jalen Williams","Chet Holmgren","Cason Wallace","Isaiah Hartenstein"}),
        new TeamData("Orlando Magic","0077c0",new string[]{"Paolo Banchero","Franz Wagner","Desmond Bane","Wendell Carter Jr.","Jalen Suggs"}),
        new TeamData("Philadelphia 76ers","ed174c",new string[]{"Tyrese Maxey","Jaylen Brown","LeBron James","Joel Embiid","VJ Edgecombe"}),
        new TeamData("Phoenix Suns","e56020",new string[]{"Devin Booker","Dillon Brooks","Jalen Green","Miles Bridges","Oso Ighodaro"}),
        new TeamData("Portland Trail Blazers","e03a3e",new string[]{"Deni Avdija","Ja Morant","Damian Lillard","Donovan Clingan","Toumani Camara"}),
        new TeamData("Sacramento Kings","5a2d81",new string[]{"Domantas Sabonis","Zach LaVine","Darius Acuff Jr.","De'Andre Hunter","Keegan Murray"}),
        new TeamData("San Antonio Spurs","8a8d8f",new string[]{"Victor Wembanyama","Stephon Castle","De'Aaron Fox","Devin Vassell","Julian Champagnie"}),
        new TeamData("Toronto Raptors","ce1141",new string[]{"Kawhi Leonard","Scottie Barnes","RJ Barrett","Immanuel Quickley","Jakob Poeltl"}),
        new TeamData("Utah Jazz","3e2680",new string[]{"Keyonte George","Lauri Markkanen","Jaren Jackson Jr.","Darryn Peterson","Jusuf Nurkić"}),
        new TeamData("Washington Wizards","002b5c",new string[]{"Trae Young","Anthony Davis","AJ Dybantsa","Alex Sarr","Kyshawn George"})
    };
}#if UNITY_EDITOR
using System.IO;
using UnityEditor;
using UnityEditor.Build.Reporting;
using UnityEngine;

public static class BuildAndroid
{
    public static void PerformBuild()
    {
        const string output = "Build/Android/CourtSuperstar.apk";
        Directory.CreateDirectory("Build/Android");

        EditorUserBuildSettings.SwitchActiveBuildTarget(
            BuildTargetGroup.Android,
            BuildTarget.Android
        );

        EditorUserBuildSettings.buildAppBundle = false;

        PlayerSettings.productName = "Court Superstar";
        PlayerSettings.companyName = "Court Superstar Studio";
        PlayerSettings.applicationIdentifier = "com.courtsuperstar.game";
        PlayerSettings.bundleVersion = "1.0.0";
        PlayerSettings.Android.bundleVersionCode = 1;
        PlayerSettings.Android.minSdkVersion = AndroidSdkVersions.AndroidApiLevel23;
        PlayerSettings.Android.targetSdkVersion = AndroidSdkVersions.AndroidApiLevelAuto;
        PlayerSettings.Android.targetArchitectures = AndroidArchitecture.ARM64;
        PlayerSettings.defaultInterfaceOrientation = UIOrientation.LandscapeLeft;

        PlayerSettings.SetScriptingBackend(
            BuildTargetGroup.Android,
            ScriptingImplementation.IL2CPP
        );

        var scenes = new[] { "Assets/Scenes/Main.unity" };

        foreach (var scene in scenes)
        {
            if (!File.Exists(scene))
                throw new FileNotFoundException("Build scene not found", scene);
        }

        var options = new BuildPlayerOptions
        {
            scenes = scenes,
            locationPathName = output,
            target = BuildTarget.Android,
            options = BuildOptions.None
        };

        BuildReport report = BuildPipeline.BuildPlayer(options);

        if (report.summary.result != BuildResult.Succeeded)
        {
            throw new System.Exception(
                "Android build failed: " +
                report.summary.result +
                " (" + report.summary.totalErrors + " errors)"
            );
        }

        Debug.Log("APK created: " + Path.GetFullPath(output));
    }
}
#endifusing System.Collections;
using UnityEngine;
using UnityEngine.EventSystems;

/// <summary>
/// Runtime-built Court Superstar Unity port.
/// No external assets required.
/// </summary>
public class CourtSuperstarGame : MonoBehaviour
{
    const float CourtX = 14f, CourtZ = 7.5f;

    readonly Vector2[] spots =
    {
        new Vector2(8,0),
        new Vector2(6,5.5f),
        new Vector2(6,-5.5f),
        new Vector2(1.5f,5),
        new Vector2(2.5f,-4)
    };

    GameObject[] players = new GameObject[10];
    Vector3[] velocity = new Vector3[10];

    int[] overall = new int[10];
    float[] impact = new float[10];

    GameObject ball, courtRoot, ring;

    Material homeMat, awayMat, ballMat, woodMat;

    Camera cam;

    int homeTeam = 1;
    int awayTeam = 13;
    int holder = 0;
    int controlled = 0;
    int offense = 0;
    int setIndex = 0;
    int quarter = 1;

    int[] score = { 0, 0 };

    float gameClock = 720;
    float shotClock = 24;
    float stamina = 1;
    float shotCharge = 0;
    float shotFlight = 0;
    float aiTimer = 0;

    bool menu = true;
    bool shooting = false;
    bool ballFlying = false;
    bool alleyPending = false;

    int screenPlayer = -1;

    Vector2 touchMove;
    int joystickFinger = -1;
    Vector2 joystickOrigin;

    string status = "MAÇ HAZIR";

    string[] sets =
    {
        "SERBEST HÜCUM",
        "HIGH PICK & ROLL",
        "PICK & POP",
        "HORNS",
        "MOTION / SPLIT"
    };

    GUIStyle titleStyle;
    GUIStyle labelStyle;
    GUIStyle buttonStyle;

    void Start()
    {
        Application.targetFrameRate = 60;
        Screen.orientation = ScreenOrientation.LandscapeLeft;

        BuildMaterials();
        BuildCourt();
        BuildPlayers();
        BuildBall();
        BuildCamera();
    }

    void BuildMaterials()
    {
        homeMat = Mat(Color.white);
        awayMat = Mat(Color.white);
        ballMat = Mat(new Color(.85f, .25f, .04f));
        woodMat = Mat(new Color(.58f, .34f, .18f));
    }

    Material Mat(Color c)
    {
        var m = new Material(Shader.Find("Standard"));
        m.color = c;
        return m;
    }

    GameObject Cube(
        string n,
        Vector3 p,
        Vector3 scale,
        Material m,
        Transform parent = null)
    {
        var g = GameObject.CreatePrimitive(PrimitiveType.Cube);

        g.name = n;
        g.transform.position = p;
        g.transform.localScale = scale;

        if (parent)
            g.transform.SetParent(parent);

        g.GetComponent<Renderer>().material = m;

        return g;
    }

    void BuildCourt()
    {
        courtRoot = new GameObject("Court & Arena").transform;

        Cube(
            "Hardwood",
            new Vector3(0, -.16f, 0),
            new Vector3(28, .3f, 15),
            woodMat,
            courtRoot
        );

        var line = Mat(new Color(.94f, .91f, .82f));

        Cube(
            "Sideline A",
            new Vector3(0, .005f, 7.3f),
            new Vector3(27.5f, .02f, .07f),
            line,
            courtRoot
        );

        Cube(
            "Sideline B",
            new Vector3(0, .005f, -7.3f),
            new Vector3(27.5f, .02f, .07f),
            line,
            courtRoot
        );

        Cube(
            "Center line",
            new Vector3(0, .01f, 0),
            new Vector3(.07f, .02f, 14.6f),
            line,
            courtRoot
        );

        for (int side = -1; side <= 1; side += 2)
        {
            float x = side * 11.1f;

            Cube(
                "Paint",
                new Vector3(x, .012f, 0),
                new Vector3(5.8f, .025f, 4.9f),
                Mat(new Color(.08f, .13f, .24f)),
                courtRoot
            );

            Cube(
                "Backboard",
                new Vector3(side * 13.0f, 3.35f, 0),
                new Vector3(.12f, 1.05f, 1.85f),
                Mat(new Color(.75f, .86f, .94f)),
                courtRoot
            );

            Cube(
                "Stanchion",
                new Vector3(side * 14.1f, 1.55f, 0),
                new Vector3(.25f, 3f, .25f),
                Mat(new Color(.12f, .2f, .38f)),
                courtRoot
            );

            var hoop = GameObject.CreatePrimitive(
                PrimitiveType.Cylinder
            );

            hoop.name = "Rim";

            hoop.transform.position =
                new Vector3(side * 12.35f, 3.05f, 0);

            hoop.transform.localScale =
                new Vector3(.46f, .035f, .46f);

            hoop.GetComponent<Renderer>().material =
                Mat(new Color(1, .25f, .08f));
        }

        Cube(
            "Arena rear",
            new Vector3(0, 5.5f, 10),
            new Vector3(34, 11, .3f),
            Mat(new Color(.035f, .045f, .075f)),
            courtRoot
        );

        for (int z = -1; z <= 1; z += 2)
        {
            Cube(
                "LED board",
                new Vector3(0, .45f, z * 7.65f),
                new Vector3(27, .65f, .2f),
                Mat(new Color(.03f, .32f, .34f)),
                courtRoot
            );
        }

        RenderSettings.ambientLight =
            new Color(.55f, .55f, .62f);

        var light = new GameObject("Arena key light")
            .AddComponent<Light>();

        light.type = LightType.Directional;
        light.intensity = 1.15f;
        light.transform.rotation =
            Quaternion.Euler(52, -28, 0);
    }

    GameObject MakePlayer(
        string name,
        Material jersey,
        int index)
    {
        var root = new GameObject(name);

        root.transform.position = Vector3.zero;

        var body = GameObject.CreatePrimitive(
            PrimitiveType.Capsule
        );

        body.name = "Player body";
        body.transform.SetParent(root.transform);
        body.transform.localPosition =
            new Vector3(0, 1, 0);

        body.transform.localScale =
            new Vector3(.62f, 1f, .62f);

        body.GetComponent<Renderer>().material = jersey;

        var head = GameObject.CreatePrimitive(
            PrimitiveType.Sphere
        );

        head.transform.SetParent(root.transform);
        head.transform.localPosition =
            new Vector3(0, 2.05f, 0);

        head.transform.localScale =
            Vector3.one * .38f;

        head.GetComponent<Renderer>().material =
            Mat(new Color(.62f, .43f, .3f));

        var tag = new GameObject("Overall")
            .AddComponent<TextMesh>();

        tag.transform.SetParent(root.transform);
        tag.transform.localPosition =
            new Vector3(0, 2.55f, 0);

        tag.characterSize = .08f;
        tag.anchor = TextAnchor.MiddleCenter;
        tag.color = Color.white;
        tag.text = "OVR 70";

        overall[index] = 70;

        return root;
    }

    void BuildPlayers()
    {
        for (int i = 0; i < 10; i++)
        {
            players[i] = MakePlayer(
                "Player " + i,
                i < 5 ? homeMat : awayMat,
                i
            );
        }
    }

    void BuildBall()
    {
        ball = GameObject.CreatePrimitive(
            PrimitiveType.Sphere
        );

        ball.name = "Basketball";
        ball.transform.localScale = Vector3.one * .34f;

        ball.GetComponent<Renderer>().material = ballMat;
    }

    void BuildCamera()
    {
        var go = new GameObject("Broadcast Camera");

        cam = go.AddComponent<Camera>();

        cam.fieldOfView = 42;

        cam.transform.position =
            new Vector3(0, 19, -23);

        cam.transform.rotation =
            Quaternion.Euler(37, 0, 0);

        cam.backgroundColor =
            new Color(.025f, .035f, .065f);

        cam.clearFlags = CameraClearFlags.SolidColor;
    }

    Color Hex(string h)
    {
        Color c;

        ColorUtility.TryParseHtmlString("#" + h, out c);

        return c;
    }

    void DressTeams()
    {
        homeMat.color =
            Hex(TeamDatabase.Teams[homeTeam].hex);

        awayMat.color =
            Hex(TeamDatabase.Teams[awayTeam].hex);

        for (int i = 0; i < 10; i++)
        {
            var t = TeamDatabase.Teams[
                i < 5 ? homeTeam : awayTeam
            ];

            players[i].name = t.players[i % 5];

            players[i]
                .GetComponentInChildren<Renderer>()
                .material = i < 5 ? homeMat : awayMat;

            var tag = players[i]
                .GetComponentInChildren<TextMesh>();

            tag.text = "OVR " + overall[i];
        }
    }

    void StartGame()
    {
        if (homeTeam == awayTeam)
        {
            status = "Aynı takımla maç yapılamaz.";
            return;
        }

        DressTeams();

        menu = false;

        score[0] = score[1] = 0;

        quarter = 1;
        gameClock = 720;
        shotClock = 24;
        offense = 0;
        holder = 0;
        controlled = 0;
        stamina = 1;

        SetupPossession();

        status = "TIP-OFF";
    }

    void SetupPossession()
    {
        for (int i = 0; i < 10; i++)
        {
            int team = i / 5;
            int slot = i % 5;

            Vector2 s = spots[slot];

            float x = team == offense ? -s.x : s.x;

            players[i].transform.position =
                new Vector3(x, 0, s.y);

            velocity[i] = Vector3.zero;
        }

        holder = offense * 5;

        controlled = offense == 0 ? holder : 0;

        ballFlying = false;

        ball.transform.position =
            players[holder].transform.position +
            Vector3.up * 1.2f;
    }

    void CallSet(int s)
    {
        setIndex = (s + sets.Length) % sets.Length;

        screenPlayer = offense * 5 + 4;

        status = sets[setIndex] + " ÇAĞRILDI";
    }

    void RecordImpact(int i, float v)
    {
        impact[i] += v;

        overall[i] = Mathf.Clamp(
            Mathf.RoundToInt(70 + impact[i] * .35f),
            45,
            99
        );

        var tag = players[i].GetComponentInChildren<TextMesh>();

        if (tag)
            tag.text = "OVR " + overall[i];
    }

    void Update()
    {
        if (menu)
        {
            ReadMenuGamepad();
            return;
        }

        float dt = Time.deltaTime;

        if (!shooting)
        {
            gameClock -= dt;
            shotClock -= dt;
        }

        if (gameClock <= 0)
        {
            quarter++;

            if (quarter > 4)
            {
                status = "MAÇ BİTTİ";
                menu = true;
                return;
            }

            gameClock = 720;
            status = "PERİYOT " + quarter;
        }

        if (shotClock <= 0)
        {
            status = "24 SANİYE İHLALİ";
            ChangePossession();
        }

        ReadTouchJoystick();
        ReadControls();
        MovePlayers(dt);

        if (
            holder >= 0 &&
            holder / 5 != 0 &&
            !shooting &&
            !ballFlying
        )
        {
            aiTimer += dt;

            if (aiTimer > 1.35f)
            {
                aiTimer = 0;
                AIPlay();
            }
        }
        else
        {
            aiTimer = 0;
        }

        if (shooting)
        {
            shotCharge += dt;

            if (shotCharge > 1.1f)
                ReleaseShot();
        }

        if (ballFlying)
        {
            shotFlight += dt;

            ball.transform.position =
                Vector3.Lerp(
                    ball.transform.position,
                    shotTarget,
                    .11f
                ) +
                Vector3.up *
                Mathf.Sin(shotFlight * 3) * .06f;

            if (shotFlight > 1.15f)
                ResolveShot();
        }
        else if (holder >= 0 && !shooting)
        {
            ball.transform.position =
                players[holder].transform.position +
                Vector3.up *
                (
                    1.05f +
                    Mathf.Abs(Mathf.Sin(Time.time * 9)) * .12f
                );
        }
    }

    Vector3 shotTarget;
    bool aiAction;

    void ReadMenuGamepad()
    {
        if (Input.GetKeyDown(KeyCode.JoystickButton0))
            StartGame();

        if (Input.GetKeyDown(KeyCode.Return))
            StartGame();
    }

    void ReadTouchJoystick()
    {
        touchMove = Vector2.zero;

        for (int i = 0; i < Input.touchCount; i++)
        {
            Touch t = Input.GetTouch(i);

            if (
                t.position.x < Screen.width * .48f &&
                t.position.y < Screen.height * .55f
            )
            {
                if (t.phase == TouchPhase.Began)
                {
                    joystickFinger = t.fingerId;
                    joystickOrigin = t.position;
                }

                if (t.fingerId == joystickFinger)
                {
                    touchMove = Vector2.ClampMagnitude(
                        (t.position - joystickOrigin) / 95f,
                        1f
                    );

                    if (
                        t.phase == TouchPhase.Ended ||
                        t.phase == TouchPhase.Canceled
                    )
                    {
                        joystickFinger = -1;
                        touchMove = Vector2.zero;
                    }
                }
            }
        }
    }

    void AIPlay()
    {
        int team = holder / 5;
        int defender = 1 - team;

        float dist = Vector3.Distance(
            players[holder].transform.position,
            new Vector3(
                team == 0 ? 12.35f : -12.35f,
                0,
                0
            )
        );

        int best = -1;
        float scoreBest = -999;

        for (
            int i = team * 5;
            i < team * 5 + 5;
            i++
        )
        {
            if (i == holder)
                continue;

            float openness = NearestDefenderDistance(i);

            float v =
                openness -
                dist * .03f +
                Random.Range(-.3f, .3f);

            if (v > scoreBest)
            {
                scoreBest = v;
                best = i;
            }
        }

        if (
            best >= 0 &&
            scoreBest > 2.5f &&
            shotClock > 3f
        )
        {
            int old = holder;

            holder = best;

            RecordImpact(old, .1f);

            status = "CPU PASI";
        }
        else
        {
            int shooter = holder;

            Vector3 p = players[shooter].transform.position;

            shotTarget = new Vector3(
                team == 0 ? 12.35f : -12.35f,
                3.05f,
                0
            );

            shotFlight = 0;
            ballFlying = true;

            float pressure = NearestDefenderDistance(shooter);

            aiAction = Random.value < Mathf.Clamp01(
                .7f -
                dist * .022f +
                Mathf.Clamp(pressure - 1, 0, 2) * .05f
            );

            status = "CPU ŞUTU";
        }
    }

    void ReadControls()
    {
        Vector2 move = new Vector2(
            Input.GetAxisRaw("Horizontal"),
            Input.GetAxisRaw("Vertical")
        );

        if (move.sqrMagnitude < .02f)
            move = touchMove;

        if (move.sqrMagnitude > .02f)
        {
            players[controlled].transform.position +=
                new Vector3(move.x, 0, move.y).normalized *
                Time.deltaTime *
                5.2f *
                (
                    Input.GetKey(KeyCode.LeftShift)
                    ? 1.28f
                    : 1
                );
        }

        if (
            Input.GetKeyDown(KeyCode.Space) ||
            Input.GetButtonDown("Fire1")
        )
            BeginShot();

        if (
            Input.GetKeyUp(KeyCode.Space) ||
            Input.GetButtonUp("Fire1")
        )
            ReleaseShot();

        if (
            Input.GetKeyDown(KeyCode.E) ||
            Input.GetButtonDown("Fire2")
        )
            Pass();

        if (Input.GetKeyDown(KeyCode.Q))
            CallSet(setIndex + 1);

        if (Input.GetKeyDown(KeyCode.R))
            SwitchPlayer();

        if (Input.GetKeyDown(KeyCode.LeftShift))
        {
        }

        if (Input.GetKeyDown(KeyCode.F))
            alleyPending = true;

        if (Input.GetKeyDown(KeyCode.C))
            CallSet(1);

        // Standard gamepad mappings:
        // Left stick, Cross/A = shot,
        // Square/X = pass, L1 = screen, R1 = pop.

        if (Input.GetKeyDown(KeyCode.JoystickButton0))
            BeginShot();

        if (Input.GetKeyUp(KeyCode.JoystickButton0))
            ReleaseShot();

        if (Input.GetKeyDown(KeyCode.JoystickButton2))
            Pass();

        if (Input.GetKeyDown(KeyCode.JoystickButton4))
            CallSet(1);

        if (Input.GetKeyDown(KeyCode.JoystickButton5))
            CallSet(2);

        if (Input.GetKeyDown(KeyCode.JoystickButton3))
            SwitchPlayer();
    }

    void MovePlayers(float dt)
    {
        for (int i = 0; i < 10; i++)
        {
            if (i == controlled)
                continue;

            int team = i / 5;

            Vector3 target;

            if (team == offense)
            {
                Vector2 s = spots[i % 5];

                target = new Vector3(
                    (team == 0 ? 1 : -1) * s.x,
                    0,
                    s.y
                );

                if (i == holder)
                {
                    target = new Vector3(
                        team == 0 ? 9 : -9,
                        0,
                        0
                    );
                }

                if (
                    setIndex == 3 &&
                    (i % 5 == 3 || i % 5 == 4)
                )
                {
                    target = new Vector3(
                        team == 0 ? 6 : -6,
                        0,
                        i % 5 == 3 ? -2.8f : 2.8f
                    );
                }

                if (
                    i == screenPlayer &&
                    holder / 5 == offense
                )
                {
                    target =
                        players[holder].transform.position +
                        new Vector3(0, 0, 1);
                }
            }
            else
            {
                int mark = offense * 5 + (i % 5);

                Vector3 m = players[mark].transform.position;

                target = m + new Vector3(
                    (team == 0 ? 1 : -1) * 1.3f,
                    0,
                    -m.z * .12f
                );
            }

            Vector3 d =
                target - players[i].transform.position;

            d.y = 0;

            if (d.magnitude > .15f)
            {
                players[i].transform.position +=
                    d.normalized *
                    Mathf.Min(4.0f * dt, d.magnitude);
            }
        }

        for (int i = 0; i < 10; i++)
        {
            var p = players[i].transform.position;

            p.x = Mathf.Clamp(p.x, -13.5f, 13.5f);
            p.z = Mathf.Clamp(p.z, -7.1f, 7.1f);

            players[i].transform.position = p;
        }
    }

    void BeginShot()
    {
        if (
            holder != controlled ||
            shooting ||
            ballFlying
        )
            return;

        shooting = true;
        shotCharge = 0;

        status = "ŞUT ZAMANLAMASI: BIRAK";
    }

    void ReleaseShot()
    {
        if (!shooting)
            return;

        shooting = false;

        float error = Mathf.Abs(shotCharge - .72f);

        int shooter = holder;

        Vector3 p = players[shooter].transform.position;

        int team = shooter / 5;

        shotTarget = new Vector3(
            team == 0 ? 12.35f : -12.35f,
            3.05f,
            0
        );

        shotFlight = 0;
        ballFlying = true;

        float distance = Vector3.Distance(p, shotTarget);

        float pressure = NearestDefenderDistance(shooter);

        float chance = Mathf.Clamp01(
            .78f -
            distance * .025f -
            error * .75f +
            Mathf.Clamp(pressure - 1, 0, 3) * .04f
        );

        aiAction = Random.value < chance;

        status = error < .12f
            ? "MÜKEMMEL ZAMANLAMA"
            : "ŞUT";
    }

    float NearestDefenderDistance(int i)
    {
        float best = 99;

        for (
            int j = (1 - i / 5) * 5;
            j < (1 - i / 5) * 5 + 5;
            j++
        )
        {
            best = Mathf.Min(
                best,
                Vector3.Distance(
                    players[i].transform.position,
                    players[j].transform.position
                )
            );
        }

        return best;
    }

    void ResolveShot()
    {
        ballFlying = false;

        int shooter = holder;
        int team = shooter / 5;

        if (aiAction)
        {
            int pts =
                Vector3.Distance(
                    players[shooter].transform.position,
                    shotTarget
                ) > 7.2f
                ? 3
                : 2;

            score[team] += pts;

            RecordImpact(
                shooter,
                pts == 3 ? 2.2f : 1.5f
            );

            status = pts + " SAYI!";
        }
        else
        {
            status = "KAÇAN ŞUT";

            RecordImpact(shooter, -.2f);
        }

        offense = 1 - team;
        shotClock = 24;

        SetupPossession();
    }

    void Pass()
    {
        if (
            holder != controlled ||
            ballFlying ||
            shooting
        )
            return;

        int best = -1;
        float bestScore = -999;

        for (
            int i = offense * 5;
            i < offense * 5 + 5;
            i++
        )
        {
            if (i == holder)
                continue;

            float openness = NearestDefenderDistance(i);

            float progress = Vector3.Distance(
                players[i].transform.position,
                new Vector3(
                    offense == 0 ? 12 : -12,
                    0,
                    0
                )
            );

            float v = openness - progress * .08f;

            if (v > bestScore)
            {
                bestScore = v;
                best = i;
            }
        }

        if (best >= 0)
        {
            int from = holder;

            holder = best;
            controlled = best;

            ball.transform.position =
                players[best].transform.position +
                Vector3.up;

            RecordImpact(from, .15f);

            status = "PAS";

            if (alleyPending)
            {
                alleyPending = false;
                status = "ALLEY-OOP PASI";
            }
        }
    }

    void SwitchPlayer()
    {
        int team = 1 - offense;

        float best = 999;

        for (
            int i = team * 5;
            i < team * 5 + 5;
            i++
        )
        {
            float d = Vector3.Distance(
                players[i].transform.position,
                players[holder].transform.position
            );

            if (d < best)
            {
                best = d;
                controlled = i;
            }
        }

        status = "SAVUNMACI DEĞİŞTİ";
    }

    void ChangePossession()
    {
        offense = 1 - offense;

        shotClock = 24;

        SetupPossession();
    }

    void OnGUI()
    {
        if (titleStyle == null)
        {
            titleStyle = new GUIStyle(GUI.skin.label)
            {
                fontSize = 32,
                fontStyle = FontStyle.Bold,
                alignment = TextAnchor.MiddleCenter
            };

            labelStyle = new GUIStyle(GUI.skin.label)
            {
                fontSize = 18,
                alignment = TextAnchor.MiddleCenter
            };

            buttonStyle = new GUIStyle(GUI.skin.button)
            {
                fontSize = 20,
                fontStyle = FontStyle.Bold
            };
        }

        if (menu)
        {
            DrawMenu();
            return;
        }

        GUI.Box(new Rect(12, 12, 360, 92), "");

        GUI.Label(
            new Rect(20, 16, 345, 38),
            TeamDatabase.Teams[homeTeam].name +
            "  " + score[0] +
            "  -  " + score[1] +
            "  " + TeamDatabase.Teams[awayTeam].name,
            labelStyle
        );

        GUI.Label(
            new Rect(20, 54, 345, 32),
            "Q" + quarter +
            "  " + Clock(gameClock) +
            "   ŞUT " + Mathf.CeilToInt(shotClock),
            labelStyle
        );

        GUI.Label(
            new Rect(Screen.width / 2 - 190, 14, 380, 35),
            status,
            labelStyle
        );

        GUI.Box(
            new Rect(12, Screen.height - 62, 220, 48),
            "DAYANIKLILIK " +
            Mathf.RoundToInt(stamina * 100) + "%"
        );

        if (
            GUI.RepeatButton(
                new Rect(
                    Screen.width - 190,
                    Screen.height - 190,
                    165,
                    78
                ),
                "ŞUT",
                buttonStyle
            )
        )
        {
            if (!shooting)
                BeginShot();
        }
        else if (shooting)
        {
            ReleaseShot();
        }

        if (
            GUI.Button(
                new Rect(
                    Screen.width - 190,
                    Screen.height - 100,
                    165,
                    70
                ),
                "PAS",
                buttonStyle
            )
        )
        {
            Pass();
        }

        if (
            GUI.Button(
                new Rect(
                    Screen.width - 380,
                    Screen.height - 100,
                    165,
                    70
                ),
                "ALLEY-OOP",
                buttonStyle
            )
        )
        {
            alleyPending = true;
            Pass();
        }

        if (
            GUI.Button(
                new Rect(
                    Screen.width - 380,
                    Screen.height - 190,
                    165,
                    78
                ),
                "PERDE / SET",
                buttonStyle
            )
        )
        {
            CallSet(setIndex + 1);
        }

        if (
            GUI.Button(
                new Rect(
                    Screen.width - 190,
                    Screen.height - 280,
                    165,
                    70
                ),
                "SAVUNMACI",
                buttonStyle
            )
        )
        {
            SwitchPlayer();
        }

        GUI.Label(
            new Rect(
                Screen.width / 2 - 180,
                Screen.height - 55,
                360,
                35
            ),
            "SOL STICK: HAREKET   ✕ ŞUT   □ PAS   L1 PERDE   R1 POP",
            labelStyle
        );
    }

    void DrawMenu()
    {
        GUI.Box(
            new Rect(0, 0, Screen.width, Screen.height),
            ""
        );

        GUI.Label(
            new Rect(0, 18, Screen.width, 54),
            "COURT  /  SUPERSTAR",
            titleStyle
        );

        GUI.Label(
            new Rect(0, 78, Screen.width, 36),
            "MAÇ KURULUMU  •  5'E 5  •  30 TAKIM",
            labelStyle
        );

        int w = Mathf.Min(420, Screen.width / 2 - 45);

        int x1 = 25;
        int x2 = Screen.width - w - 25;

        GUI.Box(
            new Rect(x1, 135, w, Screen.height - 225),
            "EV SAHİBİ"
        );

        GUI.Box(
            new Rect(x2, 135, w, Screen.height - 225),
            "DEPLASMAN"
        );

        GUI.Label(
            new Rect(x1 + 15, 165, w - 30, 35),
            TeamDatabase.Teams[homeTeam].name,
            labelStyle
        );

        GUI.Label(
            new Rect(x2 + 15, 165, w - 30, 35),
            TeamDatabase.Teams[awayTeam].name,
            labelStyle
        );

        if (
            GUI.Button(
                new Rect(x1 + 15, 210, w - 30, 45),
                "ÖNCEKİ TAKIM"
            )
        )
        {
            homeTeam = (homeTeam + 29) % 30;
        }

        if (
            GUI.Button(
                new Rect(x1 + 15, 262, w - 30, 45),
                "SONRAKİ TAKIM"
            )
        )
        {
            homeTeam = (homeTeam + 1) % 30;
        }

        if (
            GUI.Button(
                new Rect(x2 + 15, 210, w - 30, 45),
                "ÖNCEKİ TAKIM"
            )
        )
        {
            awayTeam = (awayTeam + 29) % 30;
        }

        if (
            GUI.Button(
                new Rect(x2 + 15, 262, w - 30, 45),
                "SONRAKİ TAKIM"
            )
        )
        {
            awayTeam = (awayTeam + 1) % 30;
        }

        for (int i = 0; i < 5; i++)
        {
            GUI.Label(
                new Rect(
                    x1 + 15,
                    320 + i * 32,
                    w - 30,
                    28
                ),
                TeamDatabase.Teams[homeTeam].players[i],
                labelStyle
            );

            GUI.Label(
                new Rect(
                    x2 + 15,
                    320 + i * 32,
                    w - 30,
                    28
                ),
                TeamDatabase.Teams[awayTeam].players[i],
                labelStyle
            );
        }

        if (
            GUI.Button(
                new Rect(
                    Screen.width / 2 - 145,
                    Screen.height - 75,
                    290,
                    55
                ),
                "MAÇA BAŞLA  ▶"
            )
        )
        {
            StartGame();
        }
    }

    string Clock(float t)
    {
        int s = Mathf.Max(0, Mathf.CeilToInt(t));

        return
            (s / 60).ToString("00") +
            ":" +
            (s % 60).ToString("00");
    }

    void OnGUIUnused()
    {m
    }
}
