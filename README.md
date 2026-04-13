# FlyerCard Custom Fonts

Custom font repository for the FlyerCard iOS app.

## Structure

```
├── index.json              # Font index (app fetches this)
├── source-han-sans-sc/     # 思源黑体
├── source-han-serif-sc/    # 思源宋体
├── lxgw-wenkai/            # 霞鹜文楷
├── smiley-sans/            # 得意黑
└── lxgw-neo-xihei/         # 霞鹜新晰黑
```

## Adding Fonts

1. Create a directory for the font family
2. Place `.ttf` or `.otf` files in the directory
3. Add an entry to `index.json`
4. Commit and push

## Access via jsDelivr CDN

```
https://cdn.jsdelivr.net/gh/lyleLH/flyercard-fonts@main/index.json
https://cdn.jsdelivr.net/gh/lyleLH/flyercard-fonts@main/{path-to-font-file}
```

## License

All fonts included are under [SIL Open Font License 1.1](https://openfontlicense.org/).
