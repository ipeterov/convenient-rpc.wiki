The basic usage example:

    from wrapper import API

    api = API('mytaskserver.somedomain')

    function_description = {
        "package": "my_package",
        "function": "foo"
    }

    argskwargslist = [
        [
            [42, 1], 
            {
                "bar": True,
                "spam": False
            }
        ],

        [
            [13, 2], 
            {
                "bar": False,
                "spam": True
            }
        ],
    ]

    for result in api.map(function_description, argskwargslist):
        print(result)

there is also `map_unordered` fucntion, which gives out results on no particular order.