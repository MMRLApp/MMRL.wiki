## DiscrodWidget

| Property | Required | Types                 |
|----------|----------|-----------------------|
| `token`  | Yes      | `number` or `string`  |
| `width`  | No       | `number` or `string`  |
| `height` | No       | `number` or `string`  |
| `theme`  | No       | `"dark"` or `"light"` |

**Example**

```html

<discordwidget token="351351635165" theme="light" />

```

## Open

| Property | Required                              | Types                                                       |
|----------|---------------------------------------|-------------------------------------------------------------|
| `page`   | Yes                                   | Pre defined pages, such as `settings`, `repos` or `request` |
| `url`    | Yes when `page="request"` is declared | `string`                                                    |
| `title`  | Yes when `page="request"` is declared | `string`                                                    |

**Examples**

```html

<!-- Open settings page -->
<open page="settings">Open settings</open>


<!-- Request an plain file -->
<open page="request" url="https://..." title="Other">View more</open>

```

## Video

| Property        | Required | Types                                      |
|-----------------|----------|--------------------------------------------|
| `src`           | Yes      | `string`                                   |
| `type`          | Yes      | `video/mp4`, `video/yt` or `video/youtube` |
| `poster`        | No       | `string`                                   |
| `noSupportText` | No       | `string`                                   |

**Examples**

```html

<!-- Display an normal video -->
<video src="https://..." type="video/mp4" />


<!-- Display an YouTube video -->
<video src="1FH-q0I1fJY" type="video/yt" />
<video src="https://youtu.be/1FH-q0I1fJY" type="video/youtube" />

```
