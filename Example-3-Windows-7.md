```
<baco>
	<source>
		<path>c:\baco\</path>
	</source>
	<source>
		<path>c:\Users\user\Documents\</path>
		<omit>c:\Users\user\Documents\My Music\</omit>
		<omit>c:\Users\user\Documents\My Pictures\</omit>
		<omit>c:\Users\user\Documents\My Videos\</omit>
	</source>
	<source>
		<path>c:\Users\user\Music\</path>
	</source>
	<source>
		<path>c:\Users\user\Pictures\</path>
	</source>
	<source>
		<path>c:\Users\user\Videos\</path>
	</source>
	<source>
		<path>c:\Users\user\AppData\Roaming\Mozilla\Firefox\</path>
		<take>*\</take>
		<take>*\places.sqlite</take>
	</source>
	<source>
		<path>c:\Users\user\AppData\Roaming\Thunderbird\</path>
	</source>


	<reduce>
		<age>1</age>
		<span>1:00</span>
	</reduce>
	<reduce>
		<age>7</age>
		<span>12:00</span>
	</reduce>
	<reduce>
		<age>30</age>
		<span>1</span>
	</reduce>
	<reduce>
		<age>365</age>
		<span>7</span>
	</reduce>
	<reduce>
		<age>730</age>
		<span>30</span>
	</reduce>

	<destination>e:\Backup\</destination>
</baco>
```