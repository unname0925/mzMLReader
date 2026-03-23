# mzML Reader (Java)

A Java-based tool for reading and processing mzML files (mass spectrometry data format).  
This project supports parsing mzML data, decoding binary spectra, and handling multiple files with multithreading.

---

# System Requirement
 * Java SE Runtime Environment 17(or above) is required to be installed prior to use MSReader
# How to use
```java
public class App 
{
    public static void main( String[] args ) throws IOException, DataFormatException
    {
    	// Path to the mzML file to be read
    	String filePath = "F:\\ncu\\PXD001385\\Mzml\\QEP1_SpikeIn_230914_11_15ng_270914.mzML";
    	//String filePath = "F:\\ncu\\張彙音實驗室\\資料\\PXD001385\\mzML_NoCompression\\QEP1_SpikeIn_230914_1_3ng_270914.mzML";
    	
    	// Creating instances of MzmlReader and BinaryDataProcess
    	MzmlReader reader = new MzmlReader();
    	BinaryDataProcess temp = new BinaryDataProcess();
    	
    	// Scan you want to check
    	int ScanNumber = 19372;
    	
    	// Checking the MS Level for the specified scan number,return 1 for MS1, 2 for MS2
    	int MSlevel =  reader.check_MSlevel(filePath, ScanNumber);
    	
    	// Getting String binary data for the specified scan number,
    	// Store the following data in the output List<String>:
    	// Index 0 stores "mass_data"
    	// Index 1 stores "intensity_data"
    	// Index 2 stores "Scan number"
    	// Index 3 stores "compressionType"
    	List<String> output = reader.getstring_binarydata(filePath, ScanNumber);
    	
    	
    	
    	// Decoding binary data to obtain mass and intensity data
    	// The first parameter providing the data to be decoded
    	// second parameter specifying the compression type
    	// third parameter will multiply the data by this factor
    	double[] mass_data = temp.decodeFormBinaryString(output.get(0), output.get(3), 1);
    	double[] intensity_data = temp.decodeFormBinaryString(output.get(1), output.get(3), 1); 
    	
    	String compressionType  = output.get(3);
    	
    	// Printing the MS level of the specified scan number
    	System.out.println(MSlevel);    	

    	for(int i = 0; i <mass_data.length; i++){
			System.out.print(mass_data[i]);	// Print mass data
			System.out.print(" : ");    	
			System.out.print(intensity_data[i]); // Print intensity data 	    		
			System.out.print("\n");	// Move to the next line after printing each pair
    	}
    	System.out.print("compressionType" + compressionType);	// Printing the compressionType of this file
    	
    	//MultiThread method  	
    	//Call the method to retrieve binary data from multiple scans within a specified range
    	//parameter:(String mzmlpath, int startScan, int endScan, int step) like pyhton range()
    	
    	List<List<String>> result = reader.getstring_binarydata_multiScans(filePath, 9700, 9500, -2);
    	
    	//Printing all Scans you get
    	System.out.println(result.size());
    	for(List<String>  i : result) {
    		
    		System.out.println(i.get(2));
    	}
//    	If you only need to retrieve intensity data and m/z data, you can use get_intemsity_and_mz() to directly obtain the decoded intensity and m/z values.
//    	 @return A list containing two double arrays:
//    		- The first array contains the decoded intensity data.
//    		- The second array contains the decoded m/z data.
    	List<double[]> result2 = reader.get_intemsity_and_mz(filePath, ScanNumber);
    }
}
```
