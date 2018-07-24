## Intent
Compose objects into tree structure to represent part-whole hierarchies.Composite lets clients treat individual objects and compositions of object uniformly.

## Diagram
![disgram](https://github.com/shoonie/StudyingDesignPattern/blob/master/composite_diagram.gif)

## Consequences
The Composite pattern
1. defines class hierarchies consisting of primitive objects and composite objects.
2. makes clients simple.
3. make it easier to add new kinds of components.
4. can make your design overly general.

## Implementation
1. Explicit parent references.
2. Sharing components.
3. Maximizing the Component interface.
4. Declaring the child management operations.
5. Should Component implement a list of Components?
6. Child ordering.
7. Caching to improve performance.
8. Who should delete components?
9. What's the best data structure for storing components?

## Sample Code
```C++
// ConsoleApplication2.cpp: 콘솔 응용 프로그램의 진입점을 정의합니다.
//

#include "stdafx.h"
#include <string>
#include <iostream>
#if 0
using namespace std;

// auto와 decltype 키워드를 이용한 템플릿 함수
template<typename T, typename F>
auto execute(const T& value, F func) -> decltype(func(value)) {
	return func(value);
}

class Stonewt {
private:
	enum{lbs_per_stn = 14};
	int stone;
	double pds_left;
	double pounds;

public:
	explicit Stonewt(double lbs);
	Stonewt(int stn, double lbs);
	Stonewt();
	~Stonewt();
	void show_lbs() const;
	void show_stn() const;
	operator double() const;
};

Stonewt::Stonewt(double lbs)
{
	stone = lbs / lbs_per_stn;
	pds_left = lbs -  stone * lbs_per_stn;
	pounds = lbs;
}
Stonewt::Stonewt(int stn, double lbs)
{
	stone = stn;
	pds_left = lbs;
	pounds = stn * lbs_per_stn + lbs;
}
Stonewt::Stonewt()
{
	stone = pounds = pds_left = 0;
}

Stonewt::~Stonewt()
{

}

Stonewt::operator double() const
{
	return pounds;
}
void Stonewt::show_lbs() const
{
	cout << stone << " stone,   " << pds_left << "pounds\n";
}
void Stonewt::show_stn() const
{
	cout << pounds << " pounds\n";
}
// 정수 타입 숫자를 해당 문자로 변경하는 함수
wstring number2String(const int i) {
	switch (i) {
	case 1:
		return L"one";
	case 2:
		return L"two";
	case 3:
		return L"three";
	case 4:
		return L"four";
	default:
		return L"unknown";
	}
}

// 문자 타입 숫자를 해당 정수로 변경하는 함수
int string2Number(const wstring& str) {
	if (!str.compare(L"one"))
		return 1;
	else if (!str.compare(L"two"))
		return 2;
	else if (!str.compare(L"three"))
		return 3;
	else if (!str.compare(L"four"))
		return 4;
	else
		return -1;
}


int main(int argc, char** argv)
{
	// 
//	const int theAnswer = 42;
//	auto x = theAnswer;
//	auto y = &theAnswer;
//	template <typename T>
//	class TD;
//	TD<decltype(x)> xType;
//	TD<decltype(y)> yType;

	Stonewt a(123.414);
	a.show_stn();
	a.show_lbs();

	Stonewt myCat;
	myCat = 19.6;

	wcout << execute(3, number2String) << endl;
	wcout << execute(L"three", string2Number) << endl;

	// 
	cout << "execute(3, number2String) has return type :\n"
		<< typeid(execute(3, number2String)).name() << endl;
	cout << "execute(\"three\", string2Number has return type :\n"
		<< typeid(execute(L"three", string2Number)).name() << endl;

	getchar();
	return 0;
}
#endif 
#if 0
#include <iostream>
#include <memory>
#include <string>

// Product
class Pizza
{
private:
    std::string dough;
    std::string sauce;
    std::string topping;

public:
    Pizza() { }
    ~Pizza() { }

    void SetDough(const std::string& d) { dough = d; };
    void SetSauce(const std::string& s) { sauce = s; };
    void SetTopping(const std::string& t) { topping = t; }

    void ShowPizza()
    {
        std::cout << " Yummy !!!" << std::endl
        << "Pizza with Dough as " << dough
        << ", Sauce as " << sauce
        << " and Topping as " << topping
        << " !!! " << std::endl;
    }
};

// Abstract Builder
class PizzaBuilder
{
protected:
    std::auto_ptr<Pizza> pizza;
public:
    PizzaBuilder() {}
    virtual ~PizzaBuilder() {}
    std::auto_ptr<Pizza> GetPizza() { return pizza; }

    void createNewPizzaProduct() { pizza.reset (new Pizza); }

    virtual void buildDough()=0;
    virtual void buildSauce()=0;
    virtual void buildTopping()=0;
};

// ConcreteBuilder
class HawaiianPizzaBuilder : public PizzaBuilder
{
public:
    HawaiianPizzaBuilder() : PizzaBuilder() {}
    ~HawaiianPizzaBuilder(){}

    void buildDough() { pizza->SetDough("cross"); }
    void buildSauce() { pizza->SetSauce("mild"); }
    void buildTopping() { pizza->SetTopping("ham and pineapple"); }
};

// ConcreteBuilder
class SpicyPizzaBuilder : public PizzaBuilder
{
public:
    SpicyPizzaBuilder() : PizzaBuilder() {}
    ~SpicyPizzaBuilder() {}

    void buildDough() { pizza->SetDough("pan baked"); }
    void buildSauce() { pizza->SetSauce("hot"); }
    void buildTopping() { pizza->SetTopping("pepperoni and salami"); }
};

// Director
class Waiter
{
private:
    PizzaBuilder* pizzaBuilder;
public:
    Waiter() : pizzaBuilder(NULL) {}
    ~Waiter() { }

    void SetPizzaBuilder(PizzaBuilder* b) { pizzaBuilder = b; }
    std::auto_ptr<Pizza> GetPizza() { return pizzaBuilder->GetPizza(); }
    void ConstructPizza()
    {
        pizzaBuilder->createNewPizzaProduct();
        pizzaBuilder->buildDough();
        pizzaBuilder->buildSauce();
        pizzaBuilder->buildTopping();
    }
};

// A customer ordering a pizza.
int main()
{
    Waiter waiter;

    HawaiianPizzaBuilder hawaiianPizzaBuilder;
    waiter.SetPizzaBuilder (&hawaiianPizzaBuilder);
    waiter.ConstructPizza();
    std::auto_ptr<Pizza> pizza = waiter.GetPizza();
    pizza->ShowPizza();

    SpicyPizzaBuilder spicyPizzaBuilder;
    waiter.SetPizzaBuilder(&spicyPizzaBuilder);
    waiter.ConstructPizza();
    pizza = waiter.GetPizza();
    pizza->ShowPizza();

    return EXIT_SUCCESS;
}
#endif
#if 0
typedef int Item;
class Queue
{
	enum {Q_SIZE = 10};

	struct Node
	{
		Item item;
		struct Node* next;
	};

private:
	Node * m_pFront;
	Node * m_pRear;
	int m_items;
	const int qsize;
	Queue(const Queue &q) :qsize(0) {}
	Queue & operator =(const queue &q) { return *this; }
public:
	Queue(int qs = Q_SIZE);
	~Queue();
	bool isEmpty() const {
		return m_items == 0;
	}
	bool isFull() const {
		return m_items == qsize;
	}
	int QueueCount() const
	{
		return m_items;
	}
	bool Enqueue(const Item & item);
	bool Dequeue(Item &item);
};

Queue::Queue(int qs)
	: m_pFront(NULL)
	, m_pRear(NULL)
	, m_items(0)
	, qsize(qs)
{}

Queue::~Queue()
{
	Node* temp = m_pFront;
	while(temp)
	{
		m_pFront = m_pFront->next;
		delete temp;
		temp = m_pFront;
	}
	m_pRear = NULL;
}

bool Queue::Enqueue(const Item & item)
{
	if (isFull())
		return false;
	Node * newNode = new Node;
	if (newNode == NULL)
		return false;
	newNode->item = item;
	newNode->next = NULL;
	m_items++;
	if (m_pFront == NULL)
	{
		m_pFront = newNode;
	}
	else
	{
		m_pRear->next = newNode;
	}
	m_pRear = newNode;
	return true;
}

bool Queue::Dequeue(Item &item)
{
	if (m_pFront == NULL)
		return false;
	item = m_pFront->item;
	m_items--;
	Node* temp = m_pFront;
	m_pFront = m_pFront->next;
	delete temp;
	if (m_items == 0)
		m_pRear = NULL;
	return true;
}

int main()
{
	Queue aQueue;
	aQueue.Enqueue(2);
	aQueue.Enqueue(3);
	aQueue.Enqueue(4);
	aQueue.Enqueue(5);
	aQueue.Enqueue(6);

	Item aItem;
	aQueue.Dequeue(aItem);
	aQueue.Dequeue(aItem);
	aQueue.Dequeue(aItem);
	aQueue.Dequeue(aItem);
	
}
#endif
#if 0
#include <vector>
#include <tuple>
#include <iostream>
using namespace std;
class Widget
{
public:
	bool isHighPriority() { return true; }
private:
	bool m_isHighpriority;
	int x;
	int y;
	int z;

};
std::vector <bool> feature(const Widget &w)
{
	std::vector <bool> retValues = { true, true, true, false, false, true };
	return retValues;
}
std::vector <size_t>primeFactors(size_t x)
{
	std::vector <size_t> t = { 2,3,4,5 };
	return t;
}
int main()
{
#if 0
	enum class Color { black, white, red };
	vector < size_t> primeFactors ( size_t x);

	Color c = Color::red;

	if (static_cast<double>(c) < 14.5)
	{
		auto factors = primeFactors(static_cast<double>(c));
	}
	Widget w;
	auto highPriority = feature(w)[5];
	if (highPriority)
		cout << "high" << endl;
	else
		cout << "low" << endl;
#endif

	using UserInfo = std::tuple <std::string, std::string, std::size_t>;

	enum UserInfoFields{uiName,uiEmail,uiReputation};
	UserInfo uInfo;
	auto val = std::get<1> (uInfo);

}

#include <iostream>
using namespace std;

template <class T>
void fun(T a)
{
	cout << "The main template fun(): "
		<< a << endl;
}

template<>
void fun(int a)
{
	cout << "Specialized Template for int type: "
		<< a << endl;
}3

int main()
{
	fun<char>('a');
	fun<int>(10);
	fun<float>(10.14);
	getchar();
}


#include <iostream>
using namespace std;

class Tv;

class Remote
{
public:
	enum State { Off, On };
	enum { MinVal, MaxVal = 20 };
	enum { Antenna, Cable };
	enum { TV, VCR };
private:
	int mode;
public:
	Remote(int m = TV) :mode(m) {};
	bool volup(Tv &t);// { return t.volup(); }
	bool voldown(Tv &t);// { return t.voldown(); }
	void onoff(Tv &t);// { t.onoff(); }
	void chanup(Tv &t);// { t.chanup(); }
	void chandown(Tv &t);// { t.chandown(); }
	void set_chan(Tv &t, int c);// { t.channel = c; }
	void set_mode(Tv &t);// { t.set_mode(); }
	void set_input(Tv &t);// { t.set_input(); }
};
class Tv
{
public:
//	friend class Remote;
	friend void Remote::set_chan(Tv &t, int c);
	enum State {Off,On};
	enum {MinVal,MaxVal = 20};
	enum {Antenna, Cable};
	enum {TV,VCR};

	Tv(State s = Off, int mc = 100) : state(s), volume(5), maxChannel(mc), channel(2), mode(Cable), input(TV) {}
	void onoff() { state = (state == On) ? Off : On; }
	bool volup();
	bool voldown();
	void chanup();
	void chandown();
	void set_mode() { mode = (mode == Antenna) ? Cable : Antenna; }
	void set_input() { input = (input == TV) ? VCR : TV; }
	void setting()const;
private:
	State state;
	int volume;
	int maxChannel;
	int channel;
	int mode;
	int input;
};


inline bool Remote::volup(Tv &t) { return t.volup(); }
inline bool Remote::voldown(Tv &t) { return t.voldown(); }
inline void Remote::onoff(Tv &t) { t.onoff(); }
inline void Remote::chanup(Tv &t) { t.chanup(); }
inline void Remote::chandown(Tv &t) { t.chandown(); }
inline void Remote::set_chan(Tv &t, int c) { t.channel = c; }
inline void Remote::set_mode(Tv &t) { t.set_mode(); }
inline void Remote::set_input(Tv &t) { t.set_input(); }

bool Tv::volup()
{
	if (volume < MaxVal)
	{
		volume++;
		return true;
	}
	else
		return false;
}

bool Tv::voldown()
{
	if (volume  > MinVal)
	{
		volume--;
		return true;
	}
	else
		return false;
}

void Tv::chanup()
{
	if (channel < maxChannel)
	{
		channel++;
	}
	else
		channel = 1;
}

void Tv::chandown()
{
	if (channel > 1)
	{
		channel--;
	}
	else
		channel = maxChannel;
}

void Tv::setting() const
{
	cout << "TV is  " << (state == Off ? "Off" : "On") << endl;
	if (state == On)
	{
		cout << " Volume is set to " << volume << endl;
		cout << " Channel is set to " << channel << endl;
		cout << " mode "<< (mode == Antenna ? "Antenna" : "Cable") << endl;
		cout << "input " << (input == TV ? "TV" : "VCR") << endl;
	}
}

int main()
{
	Tv s20;
	cout << "20 inch Tv default:\n";
	s20.setting();

	s20.onoff();
	s20.chanup();
	cout << "20 inch Tv now:\n";
	s20.setting();


	Remote grey;
	grey.set_chan(s20, 10);
	grey.volup(s20);
	grey.volup(s20);

	cout << "after grey remote using. \n";
	s20.setting();

	Tv s29(Tv::On);
	s29.set_mode();
	grey.set_chan(s29, 28);
	cout << "\n s29 TV setting :\n";
	s29.setting();

	getchar();
	return 0;


}
#endif
#if 0
#include <iostream>
class Singleton
{
public:
	static Singleton& getInstance()
	{
		if (m_pInstance == nullptr)
			m_pInstance = new Singleton();
		return *m_pInstance;
	}
	static void ResetInstance()
	{
		delete m_pInstance; 
		m_pInstance = nullptr;
	}
private:
	static Singleton * m_pInstance;
	Singleton() {};
public:
	void SayHello() { std::cout << "hello"; }
	
	Singleton(Singleton const&) = delete;
	void operator=(Singleton const&) = delete;
};
Singleton * Singleton::m_pInstance = nullptr;

int main()
{
	Singleton::getInstance().SayHello();
	Singleton::getInstance().ResetInstance();
}
#endif
#include<iostream>
#include<vector>

using namespace std;

class node
{
	int val;
public:
	node(int x) :val(x) {}
	int value()const
	{
		return val;
	}
};

class IComposite
{
public:
	virtual void Display(void)const = 0;
	virtual void Add(node* elem) {}
};

class Single : public IComposite
{
	node* elem;
public:
	Single(node* x) :elem(x) {}

	void Display(void)const
	{
		cout << elem->value() << "\n";
	}

	void Add(node* elem)
	{
		cout << "Not implemented\n";
	}

	~Single()
	{
		delete elem;
	}
};

class Composite : public IComposite
{
	vector<node*> elems;
public:
	void Display(void)const
	{
		for (auto iter : elems)
		{
			cout << iter->value() << "\n";
		}
		cout << "\n";
	}

	void Add(node* elem)
	{
		elems.push_back(elem);
	}

	~Composite()
	{
		for (auto iter : elems)
		{
			delete iter;
		}
	}
};

int main()
{
	node* a = new node(5);
	node* b = new node(6);
	node* c = new node(7);
	IComposite* clientSingle = new Single(a); //leaf
	clientSingle->Display();
	clientSingle->Add(b); // can't add on the leaf
	cout << "\n";
	IComposite* clientComposite = new Composite();
	clientComposite->Add(b);
	clientComposite->Display();
	clientComposite->Add(c);
	clientComposite->Display();

	getchar();
	return 1;
}
```