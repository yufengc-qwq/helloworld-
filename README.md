# helloworld-
test-1
#include<iostream>
class Point    //基类Point类的声明

{

public:    //公有函数成员

    void InitP(float xx = 0, float yy = 0) { X = xx; Y = yy; }

    void Move(float xOff, float yOff) { X += xOff; Y += yOff; }

    float GetX() { return X; }

    float GetY() { return Y; }

private:    //私有数据成员

    float X, Y;

};
class rectangle :public Point
{
    int l;//chang
    int w;//kuang
public:
    void input_lw(int ll=20, int ww=10) { l = ll; w = ww; }
    void get_lw() { std::cout<< l << " " << w; }
};
int main()
{
    int x, y,j,k;
    rectangle a;
    x = 1; y = 2;
    a.InitP(x, y);
    a.input_lw();
    j = 2; k = 1;
    a.Move(j, k);
    std::cout << a.GetX() << " " << a.GetY() << " ";
    a.get_lw();
}
