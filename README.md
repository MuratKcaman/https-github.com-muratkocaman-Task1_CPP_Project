void printArray(std::array< std::array<int, MAXNUMBEROFCOLUMNS>, MAXNUMBEROFROWS >& arr,
                int nrrows, int nrcolumns) {

    for (int i = 0; i < nrrows; i++) {
        for (int j = 0; j < nrcolumns; j++) {
            std::cout << arr[i][j] << " ";
        }
        std::cout << std::endl;
    }
}

void fillArray(std::array< std::array<int, MAXNUMBEROFCOLUMNS>, MAXNUMBEROFROWS >& arr,
               int nrrows, int nrcolumns) {

    for (int i = 0; i < nrrows; i++) {
        for (int j = 0; j < nrcolumns; j++) {
            std::cout << "Enter element [" << i << "][" << j << "]: ";
            std::cin >> arr[i][j];
        }
    }
}
