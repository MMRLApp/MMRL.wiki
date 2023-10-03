## DiscrodWidget

| Property | Required | Types                 |
|----------|----------|-----------------------|
| `token`  | Yes      | `number` or `string`  |
| `width`  | No       | `number` or `string`  |
| `height` | No       | `number` or `string`  |
| `theme`  | No       | `"dark"` or `"light"` |

**Example**

```mdx
<DiscordWidget token="351351635165" theme="light" />
```

## List

- [MUI List API](https://mui.com/material-ui/api/list/)
- [MUI ListSubheader API](https://mui.com/material-ui/api/list-subheader/)

**Example**

```mdx
<List>
 {/* content */}
</List>

<List subheader={<ListSubheader>Settings</ListSubheader>}>
 {/* content */}
</List>
```

## ListItemText

| Property        | Required | Types        |
|-----------------|----------|--------------|
| `primary`       | Yes      | `ReactNode`  |
| `secondary`     | No       | `ReactNode`  |

**Example**

```mdx
<ListItemText primary="Default ROOTFS" secondary="/data/mkuser" />
```

## ListItemDialogEditText

| Property        | Required                     | Types                 |
|-----------------|------------------------------|-----------------------|
| `id`            | Yes                          | `string`              |
| `type`          | Yes                          | `string`              |
| `title`         | Yes                          | `ReactNode`           |
| `initialValue`  | Yes                          | `string`              |
| `scope`         | No (will fallback to `mmrl`) | `string`              |
| `description`   | No                           | `ReactNode`           |

**Example**

```mdx
<ListItemDialogEditText
    id="rootfs"
    scope="mkshrc"
    inputLabel="Path"
    type="text"
    title="Change ROOTFS"
    initialValue="/data/mkuser"
    description="Changing this path will move/create a new environment">
  <ListItemText primary="Default ROOTFS" />
</ListItemDialogEditText>
```
