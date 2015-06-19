/*
 * Creado el 22/03/2005
 *
 * TODO 
 */
package com.equifax.detbus.utils;

import java.util.*;
import java.lang.reflect.*;

import javax.naming.*;
import javax.rmi.PortableRemoteObject;
import javax.ejb.*;

import com.equifax.detbus.interfaces.*;
/**
 * @author jrincon
 *
 * TODO 
 */
public class EJBLocator {
	private Map ejbHomes = null;
	private static EJBLocator ejbLocator = null;
	private static Context ctx = null;
	
	private EJBLocator(){
		try{
			ctx = new InitialContext();
			ejbHomes = new HashMap();
		}catch(NamingException nex ){
			nex.printStackTrace();			
		}		
	}	
	public static EJBLocator getInstance(){
		
		if(ejbLocator==null){
			ejbLocator = new EJBLocator();
		}
		return ejbLocator;
	}
	
	public EJBLocalHome getEJBhome(String jndi)throws Exception{
		//it's in cache
		if(ejbHomes.containsKey(jndi)){
			return (EJBLocalHome)ejbHomes.get(jndi); 
		}
		//not yet in cache
		EJBLocalHome home = (EJBLocalHome)ctx.lookup(jndi);	
		//save it in cache
		ejbHomes.put(jndi,home);
		return home;		
	}
	
	public EJBLocalObject getEJBObject(String jndi)throws Exception{
		Object home = this.getEJBhome(jndi);
		Method m = home.getClass().getMethod("create",new Class[]{});				
		
		return (EJBLocalObject)m.invoke(home,null); 
	}
	
}
