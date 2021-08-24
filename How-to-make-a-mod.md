# Where to put a mod
By default, a mod is folder stored in `_MODS` folder where EasyERPMod is.
An example folder structure:
- EasyERPMod
  - _MODS
    - mod_by_me
    - another_mod

To create a new mod, simply create a folder inside `_MODS`

# ERP file mod
EasyERPMod simplify import/export process after you have exported the file you want. That means you will still rely on [Ego ERP Archiver](https://p2t5r.itch.io/ego-erp-archiver) to find the file you want and export it.

> _In the future, I will also create an app to simplify this process_

For example, to replace an emblem texture file (.dds) in `<steam>\F1 2021\2021_asset_groups\ui_package\texture_arrays\customisation\cstm_badge_large\emblem\emblem_chandelier.erp`, extract texture file `emblem_chandelier.ttf.dds` to:
- EasyERPMod
  - _MODS
    - mod_by_me `name of your mod`
      - 2021_asset_groups
        - ui_package
          - texture_arrays
            - customisation
              - cstm_badge_large
                - emblem
                  - emblem_chandelier.erp `this is a folder`
                    - textures [`read below`](#other-types)
                      - `emblem_chandelier.ttf.dds`

I know, I know. It looks ugly, but this allows modding **ANY** file in F1 game without having to worry about mistakenly replace an original file.

### File types
EasyERPMod supports 3 file types, the example above shows `textures` folder where you put *.dds files, here are supported types and their corresponding folders:
- Pkg Files: `packages`
- Textures: `textures`
- XML Files: `xmls`