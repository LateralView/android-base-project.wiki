## Naming Conventions

### Class name

Classes must be CamelCase formatted. For specific package suffixes read the [Architecture of directories](https://github.com/LateralView/android-lateral-skeleton/wiki/Architecture-of-directories) page. 

### Attributes members of a class

This attributes must begin with letter ‘m’ and then the representative name in camelcase.

_e.g. mEmailEditText_

Static final attributes must be in upper case underscores separated.

_e.g. PARAM_USER_NAME_

### Drawable file

type_name

_e.g. shape_circle_indicator_unselected.xml_

### Drawable asset for different resolutions

ic_name

_e.g. ic_star_

### Layout file name

* For activities:

  activity_name

  _e.g. activity_main_

* For fragments:

  fragment_name

  _e.g. fragment_sign_in_

* For list view items:

  item_name

  _e.g. item_user_

* For layouts that will be included in different files:

  layout_name

  _e.g. layout_banner_

* For components that will be included in different files:

  componentname

  _e.g. tool_bar_

### Layout component id

context_layoutname_description_viewtype

(_viewtype_ name must be formatted with the lateral standard attached at the bottom of this page)

_e.g. activity_login_password_et_

### String name

context_description

_e.g. activity_login_password_hint_

### Color name

colorname_number

_e.g. red_1_

Colors related to the app style will be named as _primary_, _primary_light_, _primary_dark_

### Dimen name

context_viewtype_description

Description refers to the property e.g. margin, padding, height, width, etc.

_e.g. activity_list_item_padding_top_

### Style name

The style name must be a simple description with CamelCase.

_e.g. FacebookButton_

### Lateral Standard for view type classes

* TextView: tv
* EditText: et
* ImageView: iv
* Switch: sw
* ListView: lv
* RecyclerView: rv
* FloatingActionButton: fab
* Button: bt
* Checkbox: cb
* RadioButton: rb
* RadioGroup: rg
* TableLayout: tl
* TableRow: tr
* RelativeLayout: rl
* LinearLayout: ll
* GridLayout: gl
* ScrollView: sv
* NestedScrollView: nsv

## Architecture of Files

### Activities and fragments files

For these files please follow this structure:

_Atributes_

* Static and final.
* Data structure. (e.g. ListView, ArrayList, HashMap, Array)
* UI variables following the order that they have in the layout. 
* Other.

_Methods_

* Constructor
* Lifecycle (e.g. onCreate(), onStart(), onResume())
* UI events (e.g. onClick())
* Public methods
* Protected methods
* Private methods
* Callbacks
* System events (e.g. onSaveInstanceState(), onBackPressed())

It's important that on every case we have to respect the order public, protected, private.

### Resources files (String, dimen and style)

This files must be structured in groups of elements divided by their context. This means that in a first group or block we will add items of a specific activity or fragment, and then we will create another block for the next activities or fragments that we create.

As an example, here's a simple string file:

```xml
<!-- Home -->
<string name="home_drawer_open">Abierto</string>
<string name="home_drawer_close">Cerrado</string>
<string name="home_search_title">Buscar</string>
<string name="home_search_hint">¿Qué estás buscando?</string>
<string name="home_menu_clear_searchbar">Borrar</string>
<string name="home_menu_voice_recognition">Buscar por voz</string>
<string name="home_no_location_toast_message">No tienes una ubicación definida</string>

<!-- Sign In -->
<string name="sign_in_toolbar_title">Iniciar sesión</string>
<string name="sign_in_google_bt">Ingresar con Google</string>
<string name="sign_in_facebook_bt">Ingresar con Facebook</string>
<string name="sign_in_progress_dialog_title">Iniciando sesión</string>
<string name="sign_in_progress_dialog_text">Esto tomará solo unos segundos…</string>
<string name="sign_in_error_message">No pudimos registrarte, por favor intenta nuevamente.</string>
```
