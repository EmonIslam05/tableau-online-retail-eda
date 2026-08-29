# Tableau Calculated Fields

## Revenue
```text
[Quantity] * [UnitPrice]
```

## Cancellation Flag
```text
IF LEFT(STR([InvoiceNo]),1) = "C"
THEN "Cancellation"
ELSE "Sale"
END
```

## Year
```text
YEAR([InvoiceDate])
```

## Month
```text
DATETRUNC('month',[InvoiceDate])
```

## Weekday
```text
DATENAME('weekday',[InvoiceDate])
```

## Hour
```text
DATEPART('hour',[InvoiceDate])
```

## Order Count
```text
COUNTD([InvoiceNo])
```

## Customer Count
```text
COUNTD([CustomerID])
```

## Average Order Value
```text
SUM([Revenue]) / COUNTD([InvoiceNo])
```
