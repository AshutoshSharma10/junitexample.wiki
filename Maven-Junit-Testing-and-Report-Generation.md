In this article we will see the below point:
      Run Junit test case 
      Generate Test Report  

Below steps we will follow to achieve the same: 

1) Create a sample Maven project in eclipse or any IDE.

2) Add the latest JUnit dependency in the pom. 
                <dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>${junit.version}</version>
			<scope>test</scope>
		</dependency>

3) Created a class whose functionality will be tested via Junit.

`package math;`  
`public class Calculation {`  
	`public static int add(int a, int b) {`  
		`return a + b;`  
	`}`  
	`public static int sub(int a, int b) {`  
		`return a - b;`  
	`}`    
`}` 

4) Created a JUnit test class to test the Calculation class.
`package math;`  
`import static org.junit.Assert.assertEquals;`  
`import static org.junit.Assert.assertNotSame;`  
`import org.junit.After;`  
`import org.junit.Before;`  
`import org.junit.Test;`  
`public class MathTest{`  
	`private int value1;`  
	`private int value2;`  
	`public MathTest() {`  
	`}`  
	`@Before`  
	`public void setUp() throws Exception {`  
		`value1 = 3;`  
		`value2 = 5;`  
	`}`  
	`@After`  
	`public void tearDown() throws Exception {`  
		`value1 = 0;`  
		`value2 = 0;`  
	`}`  
	`@Test`  
	`public void testAdd() {`  
		`int total = 8;`  
		`int sum = Calculation.add(value1, value2);`  
		`assertEquals(sum, total);`  
	`}`  
	`@Test`  
	`public void testFailedAdd() {`  
		`int total = 9;`  
		`int sum = Calculation.add(value1, value2);`  
		`assertNotSame(sum, total);`  
	`}`  
	`@Test`  
	`public void testSub() {`  
		`int total = 0;`  
		`int sub = Calculation.sub(4, 4);`  
		`assertEquals(sub, total);`  
	`}`  
`}`  

5) Run the Maven test command. 
Run As  Maven Test command will generate the file ‘math.MathTest.txt’ which will provide the test report in txt file.
The test results will be shown in the console.

6) Add dependency for maven plugin surefire to generate report in other formats.
<reporting>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-surefire-report-plugin</artifactId>
				<version>${surefire.report.version}</version>
			</plugin>
		</plugins>
	</reporting>

6) The maven ‘site’ command to generate the Html and other information.
The report will looks as below:

For complete code, please visit https://github.com/AshutoshSharma10/junitexample.git

