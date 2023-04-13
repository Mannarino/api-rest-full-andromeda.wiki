este endpoint tanto para get como para post no requiere autorizacon por token
cuando se le manda **post**, es para crear un usuario en las categorias free o platino
este endpoint _espera que se le envie un objeto con estas propiedades para crear una persona_:
      *  **name** : de tipo string es requerido
      * 
      *  **birthDay**:{type:Date,required:true },
      *  **yearPassAway**:{type:Date},
      *  **passAway**:{type:Boolean },
      *  **photo**:{type:String,required:true},
      *  **category**:{type:String, es requerido y acepta solo estos posibles valores: 'woman','man','not-specified'
      *  **viewAllowed**:{type:String, es requerido y acepta solo estos valores posibles: 'free','platino','gold'
				         
			

     
