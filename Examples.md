# Examples
## [candump](http://manpages.ubuntu.com/manpages/bionic/man1/candump.1.html)
```C++
#include <iostream>
#include <filesystem>
#include <chrono>

#include <po.h>

// Initialize the library
// This macro creates the single tone instance of the parser which holds references to the created options and provides a main, if you want write your own main the macro PO_INIT_MAIN_FILE instead can be used, 
PO_INIT_MAIN_FILE()
//PO_INIT_MAIN_FILE_WITH_SUB_PROGRAM_SUPPORT()

static po::argument<char> timestamp({ .short_name = 't', .def = 'a' });
static po::flag hardware_timestamp({ .short_name = 'H' });
static po::multi_flag increment_color_level({ .short_name = 'c' });
static po::flag binary_output({ .short_name = 'i' });
static po::flag ascii_output({ .short_name = 'a' });
static po::flag swap_byte_order({ .short_name = 'S' });
static po::argument<char> silent_mode({ .short_name = 's', .def = 0 });
static po::optional_argument<std::string> bridge({ .short_name = 'b' });
static po::optional_argument<std::string> bridge_without_loop_back({ .short_name = 'B' });
static po::argument<std::size_t> bridge_delay({ .short_name = 'u', .def = 10 });
static po::flag log_to_file({ .short_name = 'l' });
static po::flag log_to_stdout({ .short_name = 'L' });
static po::optional_argument<std::size_t> terminate_after({ .short_name = 'n' });
static po::optional_argument<std::size_t> socket_receive_buffer_size({ .short_name = 'r' });
static po::flag do_not_exit_on_device_down({ .short_name = 'D' });
static po::flag monitor_dropped_frames({ .short_name = 'd' });
static po::flag dump_can_errors_human_readable({ .short_name = 'e' });
static po::flag print_extra_msg_info({ .short_name = 'x' });
static po::flag terminate_after_msescs({ .short_name = 'T' });
static po::positional_argument<std::string> can_interfaces({ .long_name = "pos" });

int
    main(int argc, const char** argv)
{
    int result = 0;
    po::command_line::process(argc, argv);
    po::command_line::notify();
    return result;
}
```