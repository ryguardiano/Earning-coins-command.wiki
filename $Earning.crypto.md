[RYGUARDIANO](htttps://www.twitter.com/ryguardiano2)

* -$ sol2uml -h
* Usage: sol2uml <fileFolderAddress> [options]

* Generates UML diagrams from Solidity source code.
* If no file, folder or address is passes as the first argument, the working folder is used.
* When a folder is used, all *.sol files are found in that folder and all sub folders.
* A comma separated list of files and folders can also used. For example
*     sol2uml contracts,node_modules/openzeppelin-solidity

* If an Ethereum address with a 0x prefix is passed, the verified source code from Etherscan will be used. For example
*     sol2uml 0x79fEbF6B9F76853EDBcBc913e6aAE8232cFB9De9

* Options:
*   -b, --baseContractNames <value>              only output contracts connected to these comma separated base contract names
*   -f, --outputFormat <value>                   output file format: svg, png, sol, dot or all (default: "svg")
*   -o, --outputFileName <value>                 output file name
*   -d, --depthLimit <depth>                     number of sub folders that will be recursively searched for Solidity files. Default -1 is unlimited (default: -1)
*   -i, --ignoreFilesOrFolders <filesOrFolders>  comma separated list of files or folders to ignore
*   -n, --network <network>                      mainnet, polygon, bsc, ropsten, kovan, rinkeby or goerli (default: "mainnet")
*   -a, --hideAttributes                         hide class and interface attributes
*   -p, --hideOperators                          hide class and interface operators/functions
*   -e, --hideEnums                              hide enum types
*   -s, --hideStructs                            hide data structures
*   -l, --hideLibraries                          hide libraries
*   -t, --hideInterfaces                         hide interfaces
*   -r, --hideInternals                          hide private and internal attributes and operators
*   -k, --etherscanApiKey <key>                  Etherscan API Key
*   -c, --clusterFolders                         cluster contracts into source folders
*   -v, --verbose                                run with debugging statements
*   -h, --help                                   output usage information
(0x411896b8650964150bdecc0e416b9b149a51e9beee1f6826419281a5b3100779105a1f73ba033f7246e27071490d44c176ffcece68ba0bab07ad7cde94ee79c01c)
* ## https://api.kovan.etherscan.io/api?module=account&action=txlist&address=0xde0b295669a9fd93d5f28d9ec85e40f4cb697bae&startblock=0&endblock=99999999&page=1&offset=10&sort=asc&apikey=YourApiKeyToken
* ## Making valuable progress in the future 