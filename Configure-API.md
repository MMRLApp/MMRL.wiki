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

## Switch

| Property       | Required                     | Types                 |
|----------------|------------------------------|-----------------------|
| `id`           | Yes                          | `string`              |
| `defaultState` | Yes                          | `boolean` or `string` |
| `scope`        | No (will fallback to `mmrl`) | `string`              |

**Example**

```mdx
<Switch id="show_service_notify" defaultState={true} />
```

## ListItem

- [MUI ListItem API](https://mui.com/material-ui/api/list-item/)

**Example**

```mdx
<ListItem>
  <ListItemText primary="Show service notification" />
  <Switch id="show_service_notify" defaultState={true} />
</ListItem>
```

## Box

- [MUI Box API](https://mui.com/material-ui/api/box/)

**Example**

```mdx
<Box sx={{m:1}}>
  <DiscordWidget width="100%" token="..."/>
</Box>
```

## Markdown

| Property    | Required                     | Types                 |
|-------------|------------------------------|-----------------------|
| `fetch`     | No                           | `url`                 |
| `children`  | Yes (no if `fetch` is used)  | `boolean` or `string` |

**Example**

```mdx
{/* get text content from GitHub Wiki */}
<Markdown fetch="https://raw.githubusercontent.com/wiki/DerGoogler/MMRL/Changelog.md"/>

{/* or enter manully content */}
<Markdown>{`If you config don't follow this syntax then your module gets hidden until it is fixed`}</Markdown>
{/* Don't do this, you'll risk an app crash */}
<Markdown>Do not!</Markdown>
```

## OnClick

| Property    | Required | Types          |
|-------------|----------|----------------|
| `handler`   | Yes      | `function`     |
| `children`  | Yes      | `ReactNode`    |

**Example**

```mdx
<OnClick handler={openLink("https://github.com/Magisk-Modules-Alt-Repo/mkshrc/issues")}>
  <ListItemButton>
    <ListItemText primary="Report a issue" />
  </ListItemButton>
</OnClick>
```



## Tabs

- [MUI Tab API](https://mui.com/material-ui/api/tab/)
- [MUI TabContext API](https://mui.com/material-ui/api/tab-context/)
- [MUI TabList API](https://mui.com/material-ui/api/tab-list/)
- [MUI TabPanel API](https://mui.com/material-ui/api/tab-panel/)
- [MUI Tabs API](https://mui.com/material-ui/api/tabs/)

**Example**

```mdx
<TabContext value={tabValue}>
    <AppBar position="sticky"  elevation={0}>     
        <TabList onChange={handleTabChange()} indicatorColor="secondary" textColor="inherit" variant="fullWidth">
            <Tab label="General" value="1" />
            <Tab label="Changelog" value="2" />
        </TabList>
    </AppBar>
    <TabPanel sx={{p:1}} value="1">
        <Alert severity="info">
            <AlertTitle>Still in development!</AlertTitle>
            This configure screen is still in development, the api may change in future
        </Alert>
    </TabPanel>
    <TabPanel sx={{p:1}} value="2">
        <Markdown fetch="https://raw.githubusercontent.com/wiki/DerGoogler/MMRL/Changelog.md" />
    </TabPanel>
</TabContext>
```