//Iterate over class level selector
//FOREACH does not return anything

let elem = this.template.querySelectorAll('.singleFurniture')
        Array.from(elem).forEach(item=>{
            this.jobDetails = [...this.jobDetails,{
                Furniture_Type__c: item.querySelector(".furnitureType").value,
                Units__c: item.querySelector(".furnitureQty").value,
            }]
        })

Searches for all the elements having class 'singleFurniture' and creates elem Array
Within this Array, using ForEach, 
	- searching for class 'furnitureType' and 'furnitureQty'
	- Then taking its value and creating one object
	- Adding this object to jobDetails Array using Spread operator
	- Assigning final jobDetails array to same for cloning
