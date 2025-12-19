Este tutorial, adaptado de Pokecrystal (https://github.com/pret/pokecrystal/wiki/Password-system), enseña cómo implementar un sistema de contraseña (en construcción, el original está desactualizado y no funciona).

## Contenidos

1. [Instalar el panel de contraseña](#1-instalar-el-panel-de-contraseña)


## 1. Instalar el panel de contraseña

Si inspeccionamos el archivo [wram.asm](../blob/master/wram.asm), comprobaremos que, además de las variables que sirven para almacenar el nombre del jugador y del rival, hay otras tres que no se usan -- `wMomsName`, `wRedsName`, and `wGreensName`.

Este sistema de contraseña utilizará una de ellas para que así podamos meter y guardar las contraseñas.

Abrimos el archivo [constants/menu_constants.asm](../blob/master/constants/menu_constants.asm) e implementamos este cambio:

```diff
; Naming types (see engine/menus/naming_screen.asm)
	const_def
	const NAME_MON
	const NAME_PLAYER
	const NAME_RIVAL
	const NAME_MOM
	const NAME_BOX
	const NAME_FRIEND
	const NAME_6 ; duplicate of NAME_MON
	const NAME_7 ; duplicate of NAME_MON
+	const NAME_PASSWORD
DEF NUM_NAME_TYPES EQU const_value
```

Abrimos el archivo [engine/menus/naming_screen.asm](../blob/master/engine/menus/naming_screen.asm) e implementamos estos cambios:

```diff
NamingScreenJumptable:
; entries correspond to NAME_* constants
	dw .Pokemon
	dw .Player
	dw .Rival
	dw .Mom
	dw .Box
	dw .Tomodachi
	dw .Pokemon
	dw .Pokemon
+	dw .Password

	...

.FriendsNameString:
	db "おともだち　の　なまえは？@"

+.Password:
+	hlcoord 5, 2
+	ld de, .PasswordString
+	call PlaceString
+	call .StoreMonIconParams
+	ret
+
+.PasswordString:
+	db "¿CONTRASEÑA?@"
```

Abrimos el archivo [engine/menus/intro_menu.asm](../blob/master/engine/menus/intro_menu.asm) e implementamos estos cambios:

```diff
PlayerProfileSetup:
	farcall CheckMobileAdapterStatus
	jr c, .ok
	farcall InitGender
+	ld hl, TextJump_PasswordOption
+	call PrintText
+	call YesNoBox
+	ret c
+	
+	call RotateFourPalettesLeft
+	farcall ClearTileMap
+	
+	ld b, NAME_PASSWORD
+	ld de, wGreensName
+	farcall NamingScreen

	ret
.ok
	ld c, 0
	farcall InitMobileProfile
	ret

+TextJump_PasswordOption:
+	text_far Text_PasswordOption
+	text_end
```

Abrimos el archivo [data/text/common_2.asm](../blob/master/data/text/common_2.asm) e implementamos estos cambios:

```diff
_OakText5::
	text "But we don't know"
	line "everything about"
	cont "#MON yet."

	para "There are still"
	line "many mysteries to"
	cont "solve."

	para "That's why I study"
	line "#MON every day."
	prompt

+Text_PasswordOption::
+	text "¿Quieres introducir"
+	line "una contraseña?"
+	prompt
```

At this point, when starting a new game, there will be the option to enter a password, but actually entering the password does nothing. 

![password1](https://github.com/pret/pokecrystal/assets/49849140/1c557108-9542-401c-8c1a-5b8b6aeccb96)
![password2](https://github.com/pret/pokecrystal/assets/49849140/1ff7bbfa-ef10-4f28-83b2-309e0146a30d)

We've got everything we need to start having fun with passwords. Let's add a couple of effects as examples.

_Note: Entering an invalid password does nothing. In addition, there'll be no indication whether a password you enter is valid or not. You might want to add some kind of sound effect or text box letting the player know that the password they've entered is correct; however, this will make guessing passwords through trial and error significantly easier, which you may not want._