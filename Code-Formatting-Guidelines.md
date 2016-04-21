# Code Formatting Guidelines

IronVein is written using in C++ using the 2011 ISO standard (more commonly known as C++11).

Example:
	// local
	#include "myapp/header.h"

	// library
	#include "mylib/example.h"

	// standard
	#include "iostream"

	namespace MyApp
	{
		class MyAppMain
		{
			int _my_local = 5;

		public:
			MyAppMain()
			{
				std::iostream << "Number is " << this->_my_local << std::endl;
			}
		}
	}

	int main(int argc, char* argv[])
	{
		MyAppMain my_app_main;

		return 0;
	}