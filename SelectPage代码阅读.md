### ` $.fn.selectPage = Plugin`   
依赖JQuery，$.fn是Jquery对象的原型，这里在jquery对象的原型对象上挂一个selectPage之后，对于所有Jquery对象都可以调用selectPage方法来产生下拉控件功能。

全局配置选项
var defaults = {
    data: undefined,
   
    lang: 'cn',  
     
    multiple: false,  
      
    pagination: true,
      
    dropButton: true,
     
    listSize: 10,
      
    multipleControlbar: true,
      
    maxSelectLimit: 0,
     
    selectToCloseList: false,
      
    initRecord: undefined,
      
    dbTable: 'tbl',
       
    keyField: 'id',
      
    showField: 'name',
      
    searchField: undefined,
       
    andOr: 'AND',
      
    orderBy: false,
       
    pageSize: 10,
      
    params: undefined,
       
    formatItem: undefined,
      
    autoFillResult: false,
       
    autoSelectFirst: false,
      
    noResultClean: true,
       
    selectOnly: false,
       
    inputDelay: 0.5,
        
    eSelect: undefined,
     
    eOpen: undefined,
      
    eAjaxSuccess: undefined,
       
    eTagRemove: undefined,
       
    eClear: undefined
  }

