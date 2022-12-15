## Объекты

### Разделы

* ID (int)
* Название (varchar 64)
* Фоновое изображение (ссылка на картинку)

### Товары

* ID (int)
* Название (varchar 128)
* Фотография (ссылка на картинку)
* Цена (float 8,2)
* Количество (varchar 64)

Количество указывается текстом чтобы можно было указать единицу измерения.
Например: *1кг* или *100гр* или *5шт* и т.д.

### Настройки

* Ключ (varchar 64)
* Значение (может быть любого типа поэтому на бэке должно хранится в виде JSON в поле типа TEXT)

## Запросы

### Инфо для клиентской части

**GET** `/all-info`

```js
{
	settings: {
		key1: "value 1",
		key2: 123,
		key3: {
			one: 1,
			two: 2
		}
	},
	sections: [
		{
			name: "Свинина",
			background: "img87348.jpg",
			goods: [
				{
					name: "Шейка",
					photo: "img358243.jpg"
					cost: 650.00,
					amount: "1000гр"
				},
				{ ... }
			]
		},
		{ ... }
	]
}
```

## Auth

**POST** `/auth`

```js
{
	"name": "username",
	"password": "your password"
}
```

Response

```js
{
	"_status": true,
	"token": "sdlfjs9fdhj92hj3r80h0j0jda0j"
}
```

## Sections

### Add section

**POST** `/add-section`

```js
{
	"token": "sdlfjs9fdhj92hj3r80h0j0jda0j"
}
```

Response

```js
{
	"_status": true,
	"id": 1,
	"name": "Новая секция товаров",
	"background": null,
	"goods": []
}
```

### Edit section

**POST** `/edit-section`

```js
{
	"token": "sdlfjs9fdhj92hj3r80h0j0jda0j",
	"section_id": 1,
	"new_section_name": "Updated section name"
}
```

Response

```js
{
	"_status": true,
	"id": 1,
	"name": "Updated section name",
	"background": null,
	"goods": []
}
```

### Update section background

**POST** `/upload-picture/section/{sectionId}`

**This request body type has to be *FormData***

* **Field Name:** `token` 
* **Field Value:** `"sdlfjs9fdhj92hj3r80h0j0jda0j"` 
* **Field Name:** `picture` 
* **Field Value:** `File` 

Response

```js
{
	"_status": true
}
```

### Delete section

**POST** `/delete-section`

```js
{
	"token": "sdlfjs9fdhj92hj3r80h0j0jda0j",
	"section_id": 1
}
```

Response

```js
{
	"_status": true
}
```

## Products

### Add product

**POST** `/add-product`

```js
{
	"token": "sdlfjs9fdhj92hj3r80h0j0jda0j"
}
```

Response

```js
{
	"_status": true,
	"id": 1,
	"name": "Новый товар",
	"photo": null,
	"cost": null,
	"amount": null
}
```

### Edit product

**POST** `/edit-product`

```js
{
	"token": "sdlfjs9fdhj92hj3r80h0j0jda0j",
	"product_id": 1,
	"product_name": "Updated product name",
	"amount": "1000гр",
	"cost": 690,
	"section_id": 2
}
```

Response

```js
{
	"_status": true,
	"product": {
		"id": 1,
		"name": "Updated product name",
		"amount": "1000гр",
		"cost": 690,
		"photo": null
	}
}
```

### Update product background

**POST** `/upload-picture/product/{productId}`

**This request body type has to be *FormData***

* **Field Name:** `token` 
* **Field Value:** `"sdlfjs9fdhj92hj3r80h0j0jda0j"` 
* **Field Name:** `picture` 
* **Field Value:** `File` 

Response

```js
{
	"_status": true
}
```

### Delete product

**POST** `/delete-product`

```js
{
	"token": "sdlfjs9fdhj92hj3r80h0j0jda0j",
	"product_id": 1
}
```

Response

```js
{
	"_status": true
}
```

