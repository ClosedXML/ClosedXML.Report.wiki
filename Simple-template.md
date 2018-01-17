Возьмём простой пример 

![simpletemplate](https://user-images.githubusercontent.com/1150085/35029927-31d53e8a-fb6e-11e7-8e9d-0bbeae351b1b.png)

ClosedXML.Report находит строки заключённые в фигурные скобки {{ }} и заменяет их на переменные, переданные при настройке.
```c#
...
        var template = new XLTemplate(workbook);
        var cust = db.Customers.GetById(10);

        template.AddVariable(cust);
        // OR
        template.AddVariable("Company", cust.Company);
        template.AddVariable("Addr1", cust.Addr1);
        template.AddVariable("Addr2", cust.Addr2);
...

public class Customer
{
	public double CustNo { get; set; }
	public string Company { get; set; }
	public string Addr1 { get; set; }
	public string Addr2 { get; set; }
	public string City { get; set; }
	public string State { get; set; }
	public string Zip { get; set; }
	public string Country { get; set; }
	public string Phone { get; set; }
	public string Fax { get; set; }
	public double? TaxRate { get; set; }
	public string Contact { get; set; }
}

```

Формулы Excel, в которые добавлены переменные, должны быть экранированы &. Как пример: `&=CONCATENATE(Addr1;" ";Addr2)`