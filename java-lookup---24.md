package org.axp.springbootcouchbase.mvc.service;

import static org.junit.Assert.assertNotNull;

import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.JUnit4;

@RunWith(JUnit4.class)
public class JavaLookupTest {
	//@Autowired
	private ViewController viewController;
	
	@Before
	public void setUp() {
		viewController = new ViewController();
	}
	
	@Test
	public void testLookup() {
		JavaLookup.lookup("localhost");
	}
	
	@Test
	public void testLookup1() {
		JavaLookup.lookup("aa");
	}
	

	@Test
	public void tesHostnameFromIp() {
		String test = viewController.hostnameFromIp("127.0.0.1");
		assertNotNull(test);	
	}

}
