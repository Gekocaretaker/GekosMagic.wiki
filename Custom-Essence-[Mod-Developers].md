## Custom Essences

If you are a mod developer and want to add your own essences, you can register a new essence using the ESSENCES registry. You will also need to have a background texture, a fill texture, a item tag in _data/\<modid\>/tags/item/essence/\<identifier\>.json_, and a essence resource file.

The item tag is used to keep track of what items can be converted into that essence. It is recommended that you have a translation key for the item tag.
Make sure to reference this new tag in _data/gekosmagic/tags/item/essences.json_.

### Resource File

Custom essences use a file at _assets/\<modid\>/essences/\<identifier\>.json_ to manage the textures. This file has 2-4 properties. Here is an example:

    {
        "container_texture": "gekosmagic:essence/glowing",
        "container_texture_size": 16,
        "container_full_texture": "gekosmagic:essence/glowing_full"
        "container_full_texture_size": 10
    }

Container texture & full texture should lead to a texture. The size properties are the width & height of the texture used. These two are optional and default to 16 & 10. If your texture is a different size and you do not specify, it will not render correctly.