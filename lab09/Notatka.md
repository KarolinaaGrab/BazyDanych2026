## Funkcje okienkowe()
Funkcje okienkowe pozwalają wykonywać obliczenia na zestawie wierszy tabeli, które są w jakiś sposób powiązane z bieżącym wierszem. W przeciwieństwie do `GROUP BY` nie łączą wielu wierszy w jeden wiersz.

```sql
NAZWA_FUNKCJI() OVER (
    PARTITION BY kolumna
    ORDER BY kolumna
    ROWS BETWEEN zakres_poczatkowy AND zakres_koncowy
)
```

Gdzie:
* `OVER()` - określa okno, czyli zbiór wierszy, na których wykonywane są obliczenia
* `PARTITION BY` - dzieli dane na grupy (partycje)
* `ORDER BY` - ustala kolejność wierszy wewnątrz partycji
* `ROWS BETWEEN` - określa ramy okna, czyli zakres wierszy uwzględnianych w obliczeniach

Zakres:
* `CURRENT ROW` - bieżący wiersz
* `UNBOUNDED PRECEDING` - od samego początku partycji
* `UNBOUNDED FOLLOWING` - do samego końca partycji
* `N PRECEDING` - N wierszy przed bieżącym
* `N FOLLOWING` - N wierszy po bieżącym

## Przykłady
#### Suma wszystkich wynagrodzeń

```sql
SELECT
    FIRST_NAME,
    DEPARTMENT_ID,
    pensja,
    SUM(pensja) OVER () AS TOTAL_SALARY
FROM EMPLOYEE;
```

```sql
SELECT SUM(pensja)
FROM EMPLOYEE;
```

#### Suma wynagrodzeń osobno dla każdego działu

```sql
SELECT
    FIRST_NAME,
    DEPARTMENT_ID,
    pensja,
    SUM(pensja) OVER (
		PARTITION BY DEPARTMENT_ID
    ) AS TOTAL_SALARY_FOR_DEPARTMENT
FROM EMPLOYEE;
```

#### Udział procentowy wynagrodzenia pracownika w wynagrodzeniach działu

```sql
SELECT
    FIRST_NAME,
    DEPARTMENT_ID,
    pensja,
    SUM(pensja) OVER (
		PARTITION BY DEPARTMENT_ID
    ) AS TOTAL_SALARY_FOR_DEPARTMENT,
	ROUND(
        pensja / SUM(pensja) OVER (
            PARTITION BY DEPARTMENT_ID
        ) * 100,
        2
    ) AS PCT_IN_TOTAL_SALARY_FOR_DEPARTMENT
FROM EMPLOYEE;
```

#### Ranking pracowników według wynagrodzenia i numeracja wierszy
```sql
SELECT
	FIRST_NAME,
    LAST_NAME,
    DEPARTMENT_ID,
    pensja,
    RANK() OVER(
		ORDER BY pensja DESC
    ) AS RANK_WITH_GAPS,
    DENSE_RANK() OVER(
		ORDER BY pensja DESC
    ) AS DENSE_RANK_NO_GAPS,
    ROW_NUMBER() OVER(
		ORDER BY pensja DESC
    ) AS ROW_NR
FROM EMPLOYEE;
```

Gdzie:
* `RANK()` - nadaje tę samą pozycję w przypadku remisu, a kolejne pozycje pomija
* `DENSE_RANK()` - nadaje tę samą pozycję w przypadku reminsu, ale nie pomija kolejnych pozycji
* `ROW_NUMBER()` - nadaje każdemu wierszowi unikalny numer

#### Poprzednia i następna wartość

```sql
SELECT
    FIRST_NAME,
    LAST_NAME,
    pensja,
	LAG(pensja) OVER (
        ORDER BY LAST_NAME
    ) AS PREVIOUS_SALARY,
    pensja - LAG(pensja) OVER (
        ORDER BY LAST_NAME
    ) AS SALARY_DIFFERENCE
FROM EMPLOYEE;
```

Składnia:
* `LAG(column [, N [, default]])` - pobiera wartość z **poprzedniego** wiersza
* `LEAD(column [, N [, default]])` - pobiera wartość z **następnego** wiersza

gdzie:
* `column` - kolumna, z której pobierana jest wartość
* `N` - liczba wierszy przesunięcia (domyślnie 1)
* `default` - wartość zwracana, jeżeli wskazany wiersz nie istnieje (domyślnie `NULL`)

#### Suma krocząca/narastająca

```sql
SELECT
    FIRST_NAME,
    LAST_NAME,
    pensja,
    SUM(pensja) OVER (
        ORDER BY LAST_NAME
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RUNNING_TOTAL
FROM EMPLOYEE;
```

#### Średnia krocząca
```sql
SELECT
    FIRST_NAME,
    LAST_NAME,
    pensja,
    ROUND(
        AVG(pensja) OVER (
            ORDER BY LAST_NAME
            ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
        ),
        2
    ) AS MOVING_AVERAGE
FROM EMPLOYEE;
```

## Inne funkcje
* `FIRST_VALUE(column)` - zwraca wartość z pierwszego wiersza aktualnego okna
* `LAST_VALUE(column)` - zwraca wartość z ostatniego wiersza aktualnego okna
* `NTH_VALUE(column, N)` - zwraca wartość z N-tego wiersza aktualnego okna
