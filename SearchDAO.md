package search;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;

import Login.ConnectDB;

public class SearchDAO {
	ConnectDB connectDB = new ConnectDB();
	Connection conn = null;
	PreparedStatement ps = null;
	ResultSet rs = null;

	public List<CustomerForm> searchCustomers(SearchForm searchForm) {
		// Create the list of object as customer
		List<CustomerForm> customers = new ArrayList<CustomerForm>();
		StringBuffer query = new StringBuffer();
		// Search customers base on sex of customer
		query.append("SELECT * FROM MSTCUSTOMER WHERE SEX = '"+searchForm.getSex()+"'");
		if (searchForm.getCustomer_Name() != null
				|| !searchForm.getCustomer_Name().isEmpty()
				|| !searchForm.equals("")) {
			// Search customer base on name customer name or character have in
			// name customer
			query.append(" AND CUSTOMER_NAME LIKE '%"
					+ searchForm.getCustomer_Name() + "%'");
		}
		if (searchForm.getBirthDayStart().length() != 0) {
			// Search customer base on birthday of customer.
			query.append(" AND CONVERT(date, BIRTHDAY) BETWEEN '"
					+ searchForm.getBirthDayStart() + "'");
		}
		if (searchForm.getBirthDayEnd().length() != 0) {
			query.append(" AND '" + searchForm.getBirthDayEnd() + "'");
		}

		try {
			Statement statement = connectDB.getConnection().createStatement();
			/**
			 * Get output của method after search. List customer have attribute
			 * of customer search include customerid, customername, sex,
			 * birthday, address.
			 */
			ResultSet rs = statement.executeQuery(query.toString());
			while (rs.next()) {
				CustomerForm customer = new CustomerForm();
				customer.setCustomer_Id(rs.getInt("CUSTOMER_ID"));
				customer.setCustomer_Name(rs.getString("CUSTOMER_NAME"));
				customer.setSex(rs.getString("SEX"));
				customer.setBirthDay(rs.getString("BIRTHDAY"));
				customer.setAddress(rs.getString("ADDRESS"));
				customers.add(customer);
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
		/** Return result is list customer after search include attriubue
		 customerid, customername, sex, birthday, address. This attribute will
		 displayed in search list search.jsp */
		return customers;
	}

}
