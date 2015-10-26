Welcome to the calendar wiki!
This c++ program can run well in vc6.0.
When i test it in linux(CentOS Linux release 6.2 (Final)),it has some mistake:

calendar.cpp:(.text+0xe4): undefined reference to `std::cout'

calendar.cpp:(.text+0xe9): undefined reference to `std::basic_ostream<char, std::char_traits<char> >& std::operator<< <std::char_traits<char> >(std::basic_ostream<char, std::char_traits<char> >&, char const*)'
...

calendar.cpp:(.text+0x45c): undefined reference to `std::ios_base::Init::Init()'

calendar.cpp:(.text+0x461): undefined reference to `std::ios_base::Init::~Init()'

/tmp/ccVeciN5.o:(.eh_frame+0x12): undefined reference to `__gxx_personality_v0'

collect2: ld returned 1 exit status