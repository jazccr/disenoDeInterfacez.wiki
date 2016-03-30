    Panel panel;

void setup() {
  int naranja = #DE801B;
  int blanco = #FFFFFF;

  size(230,310);
  panel = newPanel();
  panel.add(
    newVBox().gap(0).position(0,0).size(230,310)
    .add(newHBox()
      .add(newTextField().columns(12).value("").id("numeros").size(228,51).fontSize(30))
    )
    
    .add(newHBox().gap(0)
      .add(newButton("C").id("borrado").fontSize(20))
      .add(newButton("±").id("masymenos").fontSize(20))
      .add(newButton("%").id("porcentaje").fontSize(20))
      .add(newButton("÷", naranja).id("division").fontSize(20).fontColor(blanco))
    )
    .add(newHBox().gap(0)
      .add(newButton("7").id("7").fontSize(20))
      .add(newButton("8").id("8").fontSize(20))
      .add(newButton("9").id("9").fontSize(20))
      .add(newButton("x", naranja).id("multiplicar").fontSize(20).fontColor(blanco))
    )
    .add(newHBox().gap(0)
      .add(newButton("4").id("4").fontSize(20))
      .add(newButton("5").id("5").fontSize(20))
      .add(newButton("6").id("6").fontSize(20))
      .add(newButton("-",naranja).id("menos").fontSize(20).fontColor(blanco))
    )
    .add(newHBox().gap(0)
      .add(newButton("1").id("1").fontSize(20))
      .add(newButton("2").id("2").fontSize(20))
      .add(newButton("3").id("3").fontSize(20))
      .add(newButton("+", naranja).id("mas").fontSize(20).fontColor(blanco))
    )
    .add(newHBox().gap(0)
      .add(newButton("0").id("cero").size(114,51).fontSize(20))
      .add(newButton(".").id("punto").size(57,51).fontSize(20))
      .add(newButton("=", naranja).id("igual").size(57,51).fontSize(20).fontColor(blanco))
     )
  );
  panel.update();
}

void draw() {
  background(255);
  panel.draw();
}

void mousePressed() {
  panel.mouseDown(mouseX,mouseY,new Click());
}

void mouseReleased() {
  panel.mouseUp(mouseX,mouseY,null);
}

void keyPressed() {
  panel.keyStroke(key,keyCode,null);
}

class Click extends Action {
  void run(Graphic g) {
    Control c = (Control)g;
    
    if (c.id()=="masymenos") 
      printPanelMasYMenos();
      
    if (c.id()=="borrado") 
      printPanelBorrado();
  
    if (c.id()=="cero") 
      printPanelValor0();
      
     if (c.id()=="1") 
      printPanelValor1();
  
       if (c.id()=="2") 
      printPanelValor2();
  
       if (c.id()=="3") 
      printPanelValor3();
  
       if (c.id()=="4") 
      printPanelValor4();
  
       if (c.id()=="5") 
      printPanelValor5();
  
       if (c.id()=="6") 
      printPanelValor6();
  
       if (c.id()=="7") 
      printPanelValor7();
  
       if (c.id()=="8") 
      printPanelValor8();
  
       if (c.id()=="9") 
      printPanelValor9();
      
      if (c.id()=="mas") 
      printPanelSuma();
      
      if (c.id()=="menos") 
      printPanelResta();
      
      if (c.id()=="igual") 
      printPanelIgual();
      
      if (c.id()=="division") 
      printPanelDivision();
      
      if (c.id()=="multiplicar") 
      printPanelMultiplicacion();
      
      if (c.id()=="porcentaje") 
      printPanelPorcentaje();
      if (c.id()=="punto") 
      printPanelPunto();
  }
  
void printPanelPunto() {
    Control numeros = (Control)panel.getById("numeros");
    String cadena;
    cadena = numeros.value();
    if(cadena.length()<=0){
    numeros.value("0.");
    }else{
      if(!existePunto(numeros.value())){
        numeros.value(numeros.value()+".");
      }
    }
    panel.update();
  }
  
   boolean existePunto(String cadena){
    boolean resul =false;
    for(int i=0; i<cadena.length();i++){
      if(cadena.substring(i, i+1).equals(".")){
        resul=true;
        break;
      }
    }
    return resul;
  }
  
    void printPanelMasYMenos() {
    Control numeros = (Control)panel.getById("numeros");
    panel.num =Integer.parseInt(numeros.value());
    numeros.value(""+panel.num*(-1));
    panel.update();
  }
  void printPanelBorrado() {
    Control numeros = (Control)panel.getById("numeros");
    panel.resul= 0;
    panel.num2= 0;
    panel.num= 0;
    numeros.value("");
    panel.update();
  }
    void printPanelValor0() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+0);
    numeros.value(""+num);
    panel.update();
  }
  
  void printPanelValor1() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+1);
    numeros.value(""+num);
    panel.update();
  }
    
  void printPanelValor2() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+2);
    numeros.value(""+num);
    panel.update();
  }
  void printPanelValor3() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+3);
    numeros.value(""+num);
    panel.update();
  }
  void printPanelValor4() {
    Control numeros = (Control)panel.getById("numeros");
    
    panel.num =Integer.parseInt(numeros.value()+4);
    numeros.value(""+panel.num);
    panel.update();
  }
  void printPanelValor5() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+5);
    numeros.value(""+num);
    panel.update();
  }
  void printPanelValor6() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+6);
    numeros.value(""+num);
    panel.update();
  }
  void printPanelValor7() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+7);
    numeros.value(""+num);
    panel.update();
  }
  void printPanelValor8() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+8);
    numeros.value(""+num);
    panel.update();
  }
  void printPanelValor9() {
    Control numeros = (Control)panel.getById("numeros");
    int num;
    num =Integer.parseInt(numeros.value()+9);
    numeros.value(""+num);
    panel.update();
  }
  
 
  void printPanelResta() {
        Control numeros = (Control)panel.getById("numeros");
   if(numeros.value()!=""){
   panel.num =Integer.parseInt(numeros.value());
    numeros.value("");
    panel.signo="-";
   }
   
    panel.update();

  }
  
  void printPanelDivision() {
     Control numeros = (Control)panel.getById("numeros");
   if(numeros.value()!=""){
   panel.num =Integer.parseInt(numeros.value());
    numeros.value("");
    panel.signo="/";
   }
    panel.update();
  
  }
  void printPanelMultiplicacion() {
     Control numeros = (Control)panel.getById("numeros");
   if(numeros.value()!=""){
   panel.num =Integer.parseInt(numeros.value());
    numeros.value("");
    panel.signo="*";
   }
    panel.update();
  }
  /////////////////////////////////////////////////////////////////
  void printPanelPorcentaje() {
    Control numeros = (Control)panel.getById("numeros");
   if(numeros.value()!=""){
   panel.num =Integer.parseInt(numeros.value());
    numeros.value("");
    panel.signo="%";
   }
    panel.update();
  }
   void printPanelSuma() {
    Control numeros = (Control)panel.getById("numeros");
   if(numeros.value()!=""){
   panel.num =Integer.parseInt(numeros.value());
    numeros.value("");
    panel.signo="+";
   }
    panel.update();
  }
  void printPanelIgual() {
     Control numeros = (Control)panel.getById("numeros");
     if(numeros.value()==""){
       //panel.num2=0;
     }else{
    panel.num2=Integer.parseInt(numeros.value());
     }
    
    if(panel.signo=="+"){
    panel.resul= panel.num + panel.num2;
  }
      if(panel.signo=="-"){
    panel.resul= panel.num - panel.num2;
  }
        if(panel.signo=="*"){
    panel.resul= panel.num * panel.num2;
  }
        if(panel.signo=="/"){
    panel.resul= panel.num / panel.num2;
  }
        if(panel.signo=="%"){
    panel.resul= panel.num * (panel.num2/100);
  }

  numeros.value(""+panel.resul);
  
    panel.update();
  }
}