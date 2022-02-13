class demo:public ConsoleGraphicsEngine {
public:
demo(){//constructor

}
virtual bool OnUserCreate(){//load any resource here and kb events 
return true;
}
virtual bool OnUserUpdate(float fElaspedTime){//clear the screen ect goes here && can be used in OnUserCreate to clear 
return true;
}
}
int main(){
demo game;
game.CreateConsoleWindow("NameOfWindow",width,height,fontheight,fontwidth);
game.OnUserCreate();//loading everything from that function
game.OnUserUpdate(1);//not neccerrry
}