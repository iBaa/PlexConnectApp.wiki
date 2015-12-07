### Basic documentation
XMLConverter is used to match the TVMLTemplates with the XML data provided by Plex Media Server. There are two classes of commands:
- structural commands controlling execution of a whole section block
- fill-in commands, only modifying their very limited scope

### Structural commands
Syntax:
```
{{CMD(param:...)}}{{ [section] }}
```

```
{{XML(adr)}}{{ }}
```
- requests information from PMS
- `adr` evaluates to an PMS address, absolute (starting with '/') or relative

```
{{COPY(tag)}}{{ }}
```
- loops through nodes named `tag` in PMS XML, adding new instances of `section` and providing sub-XML for `section` evaluation
- creates internal counter variable `ix_[tag]` (`/`replaced by `_`) (see `SET`, `GET`)
- buffers sub-XML in `elem_[tag]` (`/`replaced by `_`)

```
{{IF(condition)}}{{ }}
```
- enables the following section when condition evaluates true-ish, that is `not [empty]`, `not 0`, not `false`
- supports negation: `IF(!condition)`

```
{{CUT(condition)}}{{ }}
```
- same as `IF(condition)`, but `condition` is evaluated after the following `section`

```
{{IFNODE(tag)}}{{ }}
```
- enables the following section when a node named `tag` is present in PMS XML

```
{{PMSLOOP(tag)}}{{ }}
```
- similar to `COPY(tag)`, but loops over all connected PMSs
- optional `tag` specifies the PMS sub-group, valid options are `all`, `owned`, `shared`
- creates internal counter variable `ix_[tag]` (`/`replaced by `_`)

### Fill-in commands
Syntax:
```
{{CMD(param:...)}}
```

```
{{VAL(key:default)}}
```
- finds attribute `key` in PMS XML and returns its content
- returns to `default` if case attribute is not available
- `key` may contain node path: `node/.../attribute`

```
{{SETTING(key)}
```
- access to settings
- for valid `key`s see `Settings.swift`, examples are `transcoderQuality`, `transcoderAction`


```
{{TABLE(value:default:key:replace:...)}}
```
- table look up for replacing values
- if `value` equals `key` it is replaced by accompanying `replace` value
- if `value` is not contained in list of `key`s, `default` is returned

```
{{DURATION(period)}}
{{DURATION_HMS(period}}
```
- specialized `VAL`
- `period` (in ms) is formatted as `[min] minutes` respectively `[hours]:[min]:[sec]` or `[min][sec]`

```
{{SEASONEPISODE(season:episode}}
```
- specialized `VAL`
- `season`, `episode` are formatted like `[season]x[episode]`

```
{{CHK(condition)}}
```
- evaluates condition (`NSPredicate`)
- may be used with `IF`, `CUT`

```
{{EVAL(expression)}}
```
- evaluates expression (`NSExpression`)

```
{{PMSVAL(attribute)}}
```
- accesses database of PMSs online at last discovery
- `attribute`s as provided by `https://plex.tv/api/resources`
- `attribute` examples: `name`, `uri`, `accesstoken`

```
{{PMSCNT()}}
```
- returns the number of PMSs, online at last discovery

```
{{PMSID()}}
```
- internal id to identify PMS currently talked to

```
{{USRVAL(attribute)}}
```
- accesses myPlex user attributes
- valid `attribute`s: `name`, `email`, `token`

```
{{SET(key:value)}}
{{GET(key)}}
```
- store, retrieve variables

```
{{PATH(adr)}}
```
- `adr` evaluates to an PMS path, absolute (starting with '/') or relative

```
{{VIDEOURL(tag:part)}}
{{AUDIOURL(tag)}}
{{PHOTOURL(tag):width:height}}
```
- direct link to PMS media
- evaluates need of PMS`s transcoder feature
- `part` (optional) to support stacked videos
- `width`, `height` (both optional) to specify photo dimensions

```
{{IMAGEURL(key)}}
```
- direct link to thumbnails in PMS metadata

```
{{RESOURCURL(directory:file:extension)}}
```
- access to internal resource specified by `directory`, `file`, `extension`

```
{{TEXT()}}
```
- provisioned for localization of TVMLTemplates
