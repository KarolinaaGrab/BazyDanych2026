## CONCAT()

Funkcja `CONCAT()` służy do łączenia dwóch lub większej liczby ciągów znaków w jeden.

```sql
CONCAT(string1, string2,…)
```
Przykład:
```sql
SELECT 
	imie,
	nazwisko,
	nr_telefonu, 
	CONCAT(imie, " ", nazwisko, " ", nr_telefonu) AS wizytowka
FROM PRACOWNICY;
```
|imie|nazwisko|nr_telefonu|wizytowka|
|---|---|---|---|
|Jan|Kowalski|123456789|Jan Kowalski 123456789|

## CONCAT_WS()

Funkcja `CONCAT_WS()` służy do łączenia dwóch lub większej liczby ciągów znaków za pomocą określonego separatora. 

```sql
CONCAT_WS(separator, string1, string2,…)
```

Przykład:
```sql
SELECT
	CONCAT_WS(" ", imie, nazwisko, nr_telefonu) AS wizytowka
FROM PRACOWNICY;
```

## GROUP_CONCAT()

Funkcja `GROUP_CONCAT()` służy do łączenia wartości z wielu wierszy w jeden ciąg znaków. Umożliwia określenie kolejności łączonych wartości oraz separatora.

```sql
GROUP_CONCAT(
    expr
    [ORDER BY {unsigned_integer | col_name | expr} ASC | DESC]
    [SEPARATOR str_val]
)
```

Przykład:
```sql
SELECT
    dzial,
    GROUP_CONCAT(imie SEPARATOR ", ") AS pracownicy
FROM EMPLOYEES
GROUP BY dzial;
```
Funkcja połączy w jeden ciąg znaków imiona pracowników należących do tego samego działu.
|dzial|pracownicy|
|---|---|
|1|Adam, Jan|

## IFNULL()

Funkcja warunkowa `IFNULL()` sprawdza, czy podane wyrażenie ma wartość `NULL`. Jeżeli wartość jest różna od `NULL`, zwraca ją. W przeciwnym przypadku zwraca wartość alternatywną.

```sql
IFNULL(expression1, expression2);
```

Gdzie:
* expression1 - wyrażenie, którego wartość jest sprawdzana.
* expression2 - wyrażenie zwracane, jeśli expression1 ma wartość `NULL`.

## IF()

Funkcja warunkowa `IF()` sprawdza spełnienie określonego wyrażenia, a następnie zwraca jedną z dwóch wartości.

```sql
IF(expression, expression_true, expression_false);
```

Gdzie:
* wyrażenie, które jest sprawdzane,
* wyrażenie zwracane, jeżeli warunek jest spełniony,
* wyrażenie zwracane, jeżeli warunek nie jest spełniony.

## CASE

Instrukcja `CASE` umożliwia wykonywanie operacji warunkowych.

1. Zwraca wynik (`result`), gdy wartość (`value`) jest równa wartości porównywanej (`compare_value`).
```sql
CASE value 
	WHEN [compare_value] THEN result 
	[WHEN [compare_value] THEN result ...] 
	[ELSE result] 
END
```

2. Zwraca wynik (`result`) dla pierwszego warunku (`condition`), który jest spełniony.
 
```sql
CASE WHEN [condition] THEN result 
	[WHEN [condition] 
	THEN result ...] 
	[ELSE result] 
END
```
