
Javalookuptest

package org.axp.springbootcouchbase.mvc.service;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.JUnit4;

@RunWith(JUnit4.class)
public class JavaLookupTest {
	
	@Test
	public void testLookup() {
		JavaLookup.lookup("localhost");
	}
	
	@Test
	public void testLookup1() {
		JavaLookup.lookup("aa");
	}
	
	

}
