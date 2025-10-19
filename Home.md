# Welcome to the jscparser wiki!

# How to use this code:

## If familiar with jest, the npm test framework may be used

    const parser = require('./cparser');
    var code = "#include <stdlib.h>\n"+
        "#include <stdio.h>\n"+
        "int main(){\n"+
        "\tprint(\"Hello World\");\n"+
        "\treturn ;\n"+
        "}";
    var statements = parser.parse(code,"main.c");
    // print the ast back into c code which may or may not exactly match the original due to spacing differences with the pretty printer
    parser.print(statements); 
### Example Output

    #include <stdlib.h>
    #include <stdio.h>
    int main(){
        print("Hello World");
        return ;
    }

## To run the tests in the standard javascript test harness test directory,

    node run_test.js

## To install jest 

    npm install --save-dev jest

## to test with jest use

    npm test

### Example Output
    PASS  ./test.js
    √ test skipBlanks with no leading spaces (5 ms)
    √ test skipBlanks with leeding spaces (3 ms)
    √ test skipBlanks with carriage return line feed (1 ms)
    √ test lookAhead (1 ms)
    √ test consume (2 ms)
    √ test skipSpaces with no space
    √ test skipSpaces keepSpaces set to true with space (1 ms)
    √ test skipSpaces keepSpaces set to false with space (1 ms)
    √ test parseNumber 32bit binary 0 (3 ms)
    √ test parseNumber 32 bit binary 1 (1 ms)
    √ test parseNumber 32bit octal 0 (1 ms)
    √ test parseNumber 32 bit octal 0123 (1 ms)
    √ test parseNumber 32bit hex 0 (2 ms)
    √ test parseNumber 32 bit hex 0xFEDCBA98 (1 ms)
    √ test parseNumber 32bit dec 0 (1 ms)
    √ test parseNumber 32 bit dec 987654321 (1 ms)
    √ test parseString "test\a\b\r\n\t" (1 ms)
    √ test returnString "test\a\b\r\n\t" (1 ms)
    √ test parsing enumeration enum e_one{one_value}; (84 ms)
    √ test parsing enumeration enum e_two{one_value}; (28 ms)
    √ test basic parse (6 ms)
    √ test basic with return (5 ms)
    √ test basic with return (6 ms)
    √ test basic with return (4 ms)
    Test Suites: 1 passed, 1 total
    Tests:       24 passed, 24 total
    Snapshots:   0 total
    Time:        0.785 s, estimated 1 s
    Ran all test suites. PASS  ./test.js
 
## Ast Example

    const util = require('util');
    const parser = require('./cparser');
    var code = "#include <stdlib.h>\n"+
	"#include <stdio.h>\n"+
	"int main(){\n"+
	"\tprint(\"Hello World\");\n"+
	"\treturn ;\n"+
	"}";
    var statements = parser.parse(code,"main.c");
    console.log(util.inspect(statements, { showHidden: false, depth: null, colors: true }));

### AST Output
	[
	  {
		type: 'PreProcessorExpression',
		pos: undefined,
		typedef: { type: 'include', pathStyle: 'includeRelative', path: 'stdlib.h' }
	  },
	  {
		type: 'PreProcessorExpression',
		pos: undefined,
		typedef: { type: 'include', pathStyle: 'includeRelative', path: 'stdio.h' }
	  },
	  {
		type: 'FunctionDefinition',
		defType: { type: 'Type', modifier: [], pos: 39, name: 'int' },
		name: 'main',
		pos: 39,
		arguments: [],
		body: [
		  {
			type: 'ExpressionStatement',
			expression: {
			  type: 'CallExpression',
			  base: { type: 'Identifier', value: 'print' },
			  arguments: [
				{
				  type: 'Literal',
				  literalType: 'String',
				  value: 'Hello World',
				  pos: 58
				}
			  ],
			  pos: 52
			},
			pos: 52
		  },
		  { type: 'ReturnStatement', value: undefined, pos: 75 }
		]
	  }
	]
    