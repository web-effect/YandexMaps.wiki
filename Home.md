### Установка:
1. Установить с репозитория modx.
2. Скачать репозиторий с github.
3. Заменить папки core и assets на сайте папками со скачанного репозитория
4. Заменить элементы:
- Чанк tpl.yandexMaps из /core/components/yandexmaps/elements/chunks/chunk.tpl.yandexMaps.tpl
- Сниппет yandexMaps из /core/components/yandexmaps/elements/snippets/snippet.yandexMaps.php
- Плагин yandexMaps из /core/components/yandexmaps/elements/plugins/plugin.yandexMaps.php


### Добавленные опиции:
- openBaloonsOnStart - Открывать балун сразу при создании карты - 1 или 0, по умолчанию 0

- Layouts - Собственные шаблоны yandex через JSON  
подробнее тут: https://tech.yandex.ru/maps/doc/jsapi/2.1/ref/reference/Template-docpage/  
Пример использования:
```json
{"awg#filialPoint":"
	<div class='filial_point hover_{{state.hover}} active_{{state.active}}'>
		<div></div>
	</div>
",
"awg#filialBaloon":"
	<div class='filial_balloon tinymce'>
		{{properties.content|raw}}
	</div>
"
}
```

- geoObjectsForYandexMapArrayJSON - геообъекты в JSON  
   подробнее тут: https://tech.yandex.ru/maps/doc/jsapi/2.1/ref/reference/GeoObject-docpage/  
   Пример использования:
```json
[ {
	"type":"Feature",
	"geometry":
	{
		"type":"Point",
		"coordinates":[ [[*contacts.coords]] ]
	},
	"properties":
	{
		"content":"[[*contacts.baloon]]"
	},
	"options":
	{
		"iconLayout":"awg#filialPoint",
		"balloonLayout":"awg#filialBaloon",
		"iconShape":
		{
			"type":"Rectangle",
			"coordinates":[ [-13, -36], [13, 0] ]
		},
		"hideIconOnBalloonOpen":false
	}
} ]
```